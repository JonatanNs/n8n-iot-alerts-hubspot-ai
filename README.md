# AgroTech – Sensor alerts to HubSpot tickets (n8n)

An n8n workflow that turns every alert sent by an agricultural IoT sensor into a qualified HubSpot support ticket: normalization, CRM enrichment, deduplication, AI triage and execution logging.

Built as the capstone project of the OpenClassrooms course *Aller plus loin avec n8n* (December 2026).

![Workflow canvas](canva.png)

## How it works

```mermaid
flowchart LR
    A["Webhook POST"] --> B["Normalize alert"]
    B --> C{"Email present?"}
    C -- no --> R400["400 missing email"]
    C -- yes --> D["Search HubSpot contact"]
    D -- not found --> S1["Slack #support"] --> R404["404 unknown sensor"]
    D -- found --> E["Build AI context"]
    E --> F["Search open ticket"]
    F --> G["AI qualification<br/>Gemini + JSON schema"]
    G --> H["Validate AI output"]
    H --> I{"Ticket exists?"}
    I -- yes --> J["Update + duplicate_count +1"] --> R200["200 updated"]
    I -- no --> K["Create ticket"] --> R201["201 created"]
    D -. error .-> X["Slack #alerts"] --> R502["502 HubSpot error"]
    R200 & R201 & R400 & R404 & R502 --> L[("Execution log")]
```

1. **Intake**: the webhook receives the alert, fields are normalized (`in_*` → `out_*`) and the sensor email is checked.
2. **Enrichment**: the sensor is looked up in HubSpot to get the farm profile (`out_farm_*`).
3. **Deduplication**: the HubSpot search API looks for an open ticket with the same subject and sensor.
4. **AI triage**: an agent (Google Gemini) returns a category, an escalation level (L1/L2/L3) and a draft reply, constrained by a JSON schema.
5. **Validation**: a Code node checks the AI output against allowed values, falls back to a degraded mode if the AI fails, and forces L3 on frost or general outage.
6. **Upsert**: the existing ticket is updated and `duplicate_count` incremented, or a new ticket is created.
7. **Error handling**: Slack alerts and a proper HTTP status on every path.
8. **Observability**: one log row per execution in an n8n Data Table.

## Responses and log statuses

| HTTP | `log_status` | Meaning |
| --- | --- | --- |
| 201 | `ok` | New ticket created and qualified |
| 200 | `duplicate` | Open ticket found, `duplicate_count` incremented |
| 201 / 200 | `ok_ai_degraded` / `duplicate_ai_degraded` | Ticket handled, AI unavailable (category `unknown`) |
| 400 | `missing_email` | Alert without `device_email` |
| 404 | `unknown_sensor` | Sensor not in HubSpot, alert posted to `#support` |
| 502 | `hubspot_unavailable` | HubSpot error, alert posted to `#alerts` |
| 500 | `slack_unavailable` / `hubspot_unavailable_slack_down` | Slack alert could not be sent |

## Design choices

- **Never trust incoming data**: the AI output goes through a JSON schema with `enum` values, then through a validation node.
- **Business rules in code**: the L3 escalation on frost does not depend on the AI.
- **Degraded mode**: if the AI fails, the ticket is still created with honest fallback values.
- **Stateless workflow**: the duplicate counter lives in HubSpot, not in n8n.
- **Naming conventions**: action verbs for nodes, `in_` / `tmp_` / `out_` / `log_` prefixes for fields.

## Setup

1. **Import** `workflow.json` into n8n (*Import from File*).
2. **Credentials**: create and select a HubSpot app token (scopes for contacts and tickets), a Slack bot token and a Google Gemini API key.
3. **HubSpot**: create two custom **ticket** properties, `device_email` (single-line text) and `duplicate_count` (number).
4. **Data Table**: create a table with the string columns `log_ticket_id`, `log_source`, `log_status`, `log_escalation`, `log_executed_at`.
5. **Replace the placeholders**: `YOUR_HUBSPOT_OWNER_ID`, `YOUR_SUPPORT_CHANNEL_ID`, `YOUR_ALERTS_CHANNEL_ID`, `YOUR_DATA_TABLE_ID`.
6. **Check the pipeline stage**: closed tickets are excluded with `hs_pipeline_stage != 4` (default Support pipeline). Adjust if your pipeline differs.
7. **Activate** the workflow and use the production URL.

## Try it

```bash
curl -X POST https://<your-n8n>/webhook/alerte-incident-technique \
  -H "Content-Type: application/json" \
  -d '{"subject":"Battery low","message":"Sensor battery below 10%","severity":"warning","device_email":"sensor@farm.example"}'
```

Send the same request again to see the `200` duplicate path.

## Known limitations

- Two identical alerts arriving at the same time can create two tickets (no lock).
- `CONTAINS_TOKEN` matches words, not an exact subject.
- One alert per execution: batch processing would need a *Loop Over Items*.

## Stack

n8n · HubSpot CRM API v3 · Google Gemini · Slack · JavaScript

## Author

Jonatan NSUALU – [GitHub](https://github.com/JonatanNs)
