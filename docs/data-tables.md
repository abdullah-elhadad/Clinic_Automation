# n8n Data Tables

The workflows use two n8n Data Tables. Create them before connecting the imported workflows.

## 1. `appointments`

| Column | Suggested type | Purpose |
|---|---|---|
| `chat_id` | String | Telegram chat that should receive the reminder |
| `patient_name` | String | Patient display name used in the reminder |
| `time` | String | Appointment time (`HH:MM`) |
| `date` | String | Appointment date (`YYYY-MM-DD`) |
| `reference_number` | String | Booking reference returned by the backend |
| `reminded` | Boolean | Whether the reminder has already been sent |

The main assistant inserts a row after the backend confirms a booking. The reminder workflow filters for tomorrow's date and `reminded = false`, sends the reminder, then updates `reminded = true`.

## 2. `clinic_services`

| Column | Suggested type | Purpose |
|---|---|---|
| `service_no` | String | Stable service identifier from the backend |
| `service_name` | String | Service name |
| `price` | Number | Service price, if your clinic chooses to store it |

The sync workflow upserts rows by `service_no`. The assistant can query this table when answering service questions.

## Important

- The workflow JSON files contain placeholder Data Table IDs. After import, select the actual table in every Data Table node.
- The exact n8n Data Table UI and supported column types may vary by n8n version.
- Do not put real patient data in this repository or in screenshots shared publicly.
