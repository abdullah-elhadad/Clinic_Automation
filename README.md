# Clinic Appointment Assistant (n8n)

A Telegram-based clinic assistant built with **n8n**, an LLM agent, a clinic backend, and n8n Data Tables. The project automates common front-desk tasks while keeping appointment confirmation and patient-data handling explicit.

> **Important:** This repository contains sanitized workflow templates. It does not include credentials, API keys, live patient records, private chat IDs, or the original clinic's private endpoint/domain. You must configure your own services before activation.

## What it does

- Answers clinic questions using configured clinic information and a services table.
- Checks appointment availability before booking.
- Looks up an existing patient by phone number and creates a patient record only when needed and confirmed.
- Books an appointment through a configurable backend endpoint.
- Saves successful bookings to an appointments table for reminder delivery.
- Sends a reminder for the next day's appointments.
- Synchronizes the clinic services catalog from the backend into an n8n Data Table.
- Sends an operational alert to a configured administrator Telegram chat when the main assistant flow errors.

## Repository structure

```text
.
├── workflows/
│   ├── clinic_telegram_assistant.json
│   ├── appointment_reminders.json
│   └── services_sync.json
├── docs/
│   ├── architecture.md
│   ├── configuration.md
│   └── data-tables.md
├── .env.example
├── .gitignore
├── SECURITY.md
└── README.md
```

## Workflows

| Workflow | Purpose |
|---|---|
| `clinic_telegram_assistant.json` | Telegram conversation, patient lookup/creation, availability check, booking, service lookup, and error handling |
| `appointment_reminders.json` | Finds appointments scheduled for the next day, sends Telegram reminders, then marks them as reminded |
| `services_sync.json` | Fetches the service catalog from the backend and upserts rows into the `clinic_services` Data Table |

## Requirements

- A running n8n instance with permission to create workflows and Data Tables.
- A Telegram bot and Telegram credentials configured inside n8n.
- A Google Gemini credential configured inside n8n (or a compatible chat model node configured by you).
- A clinic backend exposing the patient, appointment, availability, and services endpoints described in [Configuration](docs/configuration.md).
- The n8n AI/LangChain nodes used by the exported workflow must be available in your n8n version.

The exported JSON files intentionally have no embedded credentials. n8n credentials are selected or created separately after import.

## Quick start

1. Clone this repository.
2. In n8n, create the required Data Tables described in [Data Tables](docs/data-tables.md).
3. Configure Telegram and Gemini credentials in n8n.
4. Configure your backend base URL and authentication credential as explained in [Configuration](docs/configuration.md).
5. Import each JSON file from `workflows/` into n8n.
6. Open the imported workflows and reconnect the appropriate credentials to Telegram, Gemini, and authenticated HTTP Request Tool nodes.
7. Replace all `YOUR_*` and `REPLACE_WITH_*` placeholders with your own configuration.
8. Test with dummy data and a private Telegram test chat before activating any workflow.
9. Activate the main assistant only after all checks pass. Activate the reminder and services-sync workflows only after their schedules and data sources have been configured.

## Privacy and safety notes

- Never commit `.env` files, API keys, Telegram bot tokens, authorization headers, patient data, phone numbers, chat IDs, or production endpoint URLs.
- Use synthetic patient records while testing.
- Restrict access to n8n and its execution logs. Workflow executions may contain patient messages and identifiers.
- Configure retention and backups according to your privacy obligations.
- The assistant is an administrative tool, not a diagnostic system. It must not diagnose, prescribe, or replace a clinician or emergency service.
- Review the workflow behavior and local legal/privacy requirements before using it with real patients.

## Limitations and items to configure

- The backend API is external to this repository; no backend implementation is included.
- Authentication is intentionally not supplied. Create your own n8n HTTP Header Auth credential and attach it to the relevant HTTP Request Tool nodes.
- Telegram and Gemini credentials are intentionally not supplied.
- Clinic identity, contact details, address, service content, and admin Telegram chat ID are placeholders and must be customized.
- The JSON exports are templates and may require small compatibility adjustments depending on your n8n version and node versions.

## Documentation

- [Architecture](docs/architecture.md)
- [Configuration](docs/configuration.md)
- [Data Tables](docs/data-tables.md)
- [Security policy](SECURITY.md)
