# Dentist Clinic Automation 🦷

An AI-powered dental clinic assistant built with **n8n**, **Google Gemini**, and **Telegram**. The project automates common front-desk tasks such as answering patient questions, checking appointment availability, booking appointments, and sending reminders.

> **Project status:** This repository contains sanitized n8n workflow exports and documentation. The clinic backend and production credentials are not included. Workflows must be configured and tested in your own n8n environment before activation.

## ✨ Main Features

- **AI Telegram Assistant:** Communicates with patients in Arabic or English and answers questions about clinic services and information.
- **Patient Management:** Searches for existing patient records by phone number and can create a new patient file after collecting consent.
- **Appointment Booking:** Checks availability, confirms the details with the patient, and then sends the booking request to the backend.
- **Appointment Reminders:** Sends Telegram reminders for appointments scheduled for the following day.
- **Services Synchronization:** Fetches clinic services from the backend and updates the local n8n Data Table.
- **Error Notifications:** Sends a fallback response to the patient and an alert to the clinic administrator when the main assistant encounters an error.

## 🧩 Workflows

The project contains three independent n8n workflows:

| Workflow | Description |
|---|---|
| `clinic_telegram_assistant.json` | Main AI assistant, patient lookup and creation, availability checking, and appointment booking. |
| `appointment_reminders.json` | Finds appointments due tomorrow, sends Telegram reminders, and marks them as reminded. |
| `services_sync.json` | Retrieves clinic services from the backend and synchronizes them with the `clinic_services` Data Table. |

## 🏗️ How It Works

```mermaid
flowchart TD
    A[Patient] --> B[Telegram Bot]
    B --> C[n8n AI Agent]
    D[Google Gemini] --> C
    C --> E[Clinic Backend API]
    C --> F[(n8n Data Tables)]
    C --> G[Patient Response]

    H[Daily Schedule] --> I[Appointment Reminders]
    I --> B

    J[Services Sync Schedule] --> K[Clinic Backend API]
    K --> F
```

The AI agent handles patient conversations and uses backend API tools for patient and appointment operations. n8n Data Tables store reminder records and synchronized clinic services.

## 🛠️ Technology Stack

- **n8n** – Workflow automation and scheduling
- **Google Gemini** – AI language model
- **Telegram Bot API** – Patient conversations and notifications
- **REST API** – Patient records, appointment availability, bookings, and services
- **n8n Data Tables** – Reminder queue and clinic services data
- **n8n AI Agent & Simple Memory** – Tool use and conversation context

## 🚀 Setup

### Requirements

- A running n8n instance with AI/LangChain nodes and Data Tables available
- Telegram bot credentials
- Google Gemini API credentials
- A clinic backend that provides the required patient, appointment, and services endpoints

### Installation

1. Clone this repository and import the three JSON files from `workflows/` into n8n.
2. Create the `appointments` and `clinic_services` Data Tables.
3. Add your Telegram and Google Gemini credentials in n8n.
4. Configure backend URLs and authentication in the HTTP Request nodes.
5. Replace clinic-specific placeholders with your own approved information.
6. Select the correct Data Tables and reconnect credentials in the imported workflows.
7. Configure the reminder schedule and the services synchronization interval.
8. Test the workflows using sample data before activating them.

See the [`docs/`](docs/) folder for additional configuration and data-table notes.

## ⚠️ Important Notes

- The backend implementation is not included; API endpoints and request fields should be verified against your backend.
- The reminder workflow is configured for 22:00 and uses the `Africa/Cairo` timezone when filtering appointments. Verify your n8n workflow timezone.
- The services synchronization schedule needs to be configured after import.
- The reminder deletion tool removes a reminder row from the n8n Data Table; it does not demonstrate cancellation of the appointment in the backend.
- The assistant is for administrative support only. It does not diagnose conditions or prescribe treatment.
- Do not commit API keys, bot tokens, patient data, or production credentials. See [SECURITY.md](SECURITY.md).

## 📁 Project Structure

```text
.
├── workflows/
│   ├── clinic_telegram_assistant.json
│   ├── appointment_reminders.json
│   └── services_sync.json
├── docs/
├── .env.example
├── .gitignore
├── README.md
└── SECURITY.md
```

---

*Built as a practical n8n automation project for dental clinic operations.*
