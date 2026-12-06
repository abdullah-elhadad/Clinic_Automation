# Configuration guide

This repository intentionally excludes secrets and private infrastructure details.

## 1. Backend endpoints

The main workflow contains placeholder URLs under `https://YOUR_BACKEND_DOMAIN/api/public/...`. Replace the host with your own backend domain and confirm that the paths and request/response schemas match your implementation.

| Operation | Method | Path |
|---|---:|---|
| Find patient by file ID | POST | `/api/public/patients/lookup` |
| Find patient by phone | POST | `/api/public/patients/by-phone` |
| Create patient | POST | `/api/public/patients` |
| Check appointment availability | POST | `/api/public/appointments/availability` |
| Create appointment | POST | `/api/public/appointments` |
| List clinic services | GET | `/api/public/services` |

### Expected request fields

- Patient lookup by ID: `patient_id`
- Patient lookup by phone: `phone`
- Create patient: `full_name`, `phone`
- Availability: `date` (`YYYY-MM-DD`), `time` (`HH:MM`, 24-hour)
- Create appointment: `date`, `time`, `patient_id`

The booking endpoint should return a successful result with a `reference_number`. The assistant is instructed not to claim that a booking succeeded if this value is missing.

The services endpoint is expected to return records containing `id`, `name`, and `price`.

> These paths and fields are inferred from the supplied workflow export. The backend implementation itself was not included, so verify its actual contract before connecting it.

## 2. HTTP authentication

The original workflow referenced an n8n HTTP Header Auth credential. That credential was removed from the public export.

In n8n:

1. Open **Credentials**.
2. Create an **HTTP Header Auth** credential using the authentication scheme required by your backend.
3. Do not paste the secret into workflow expressions or JSON files.
4. Assign the credential to each authenticated HTTP Request Tool node in the main assistant workflow.
5. Test the requests with a non-production patient record.

## 3. Telegram

1. Create or select your Telegram bot.
2. Add a Telegram API credential in n8n.
3. Assign it to the Telegram Trigger and Telegram send-message nodes.
4. Set `YOUR_ADMIN_TELEGRAM_CHAT_ID` in the Admin Alert node to the administrator's chat ID.
5. Confirm the bot can message the test chat.

Do not publish the bot token or administrator chat ID.

## 4. Gemini

Create a Google Gemini credential in n8n and assign it to the Google Gemini Chat Model node. The exported workflow does not contain an API key.

Check model availability and usage limits in your own Google AI account before production use.

## 5. Clinic-specific prompt values

The assistant prompt and reminder text contain placeholders such as `[اسم الطبيب]`, `[عنوان العيادة]`, and `[CLINIC_PHONE]`. Replace them with approved clinic information inside n8n after import.

Review the working hours, holidays, emergency guidance, service list, pricing response, and complaint handling before enabling the bot.

## 6. Import checklist

- [ ] Create the two Data Tables described in `data-tables.md`.
- [ ] Import all three workflow JSON files.
- [ ] Re-select Telegram credentials on all Telegram nodes.
- [ ] Re-select Gemini credentials on the model node.
- [ ] Re-select HTTP Header Auth credentials on backend request tools.
- [ ] Replace backend URL placeholders.
- [ ] Select the correct Data Table in each Data Table node (the exported IDs are placeholders).
- [ ] Set the admin Telegram chat ID.
- [ ] Replace clinic-specific text placeholders.
- [ ] Confirm timezone and schedule settings.
- [ ] Test availability, patient lookup, patient creation, booking, reminders, and service sync using dummy data.
