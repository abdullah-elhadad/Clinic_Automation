# Dentist Clinic Automation

An AI-powered dental clinic front-desk assistant built with **n8n**, **Google Gemini**, **Telegram**, a clinic **REST API**, and **n8n Data Tables**.

The project automates patient conversations, appointment booking, appointment reminders, and clinic-service synchronization. It is designed as an administrative assistant: it does not diagnose patients, prescribe medication, or replace a dental professional.

> **Repository status:** This repository contains sanitized n8n workflow exports and implementation documentation. It does not include the clinic backend implementation, production credentials, API keys, Telegram bot tokens, private chat IDs, or patient records. The workflows must be configured and tested in your own n8n environment before activation.

---

## Table of contents

- [Project overview](#project-overview)
- [Main capabilities](#main-capabilities)
- [Workflow architecture](#workflow-architecture)
- [Workflow details](#workflow-details)
  - [1. Telegram AI Clinic Assistant](#1-telegram-ai-clinic-assistant)
  - [2. Appointment Reminder Automation](#2-appointment-reminder-automation)
  - [3. Clinic Services Synchronization](#3-clinic-services-synchronization)
- [Appointment booking lifecycle](#appointment-booking-lifecycle)
- [AI assistant behavior and business rules](#ai-assistant-behavior-and-business-rules)
- [Technology stack](#technology-stack)
- [Data tables](#data-tables)
- [Backend API contract](#backend-api-contract)
- [Installation and setup](#installation-and-setup)
- [Testing checklist](#testing-checklist)
- [Security and patient privacy](#security-and-patient-privacy)
- [Current scope and limitations](#current-scope-and-limitations)
- [Repository structure](#repository-structure)

---

## Project overview

Dental clinics handle repetitive front-desk interactions every day: answering questions about services, collecting patient details, checking appointment availability, booking visits, and reminding patients before their appointments.

This project uses an n8n-orchestrated AI agent to automate these administrative interactions through Telegram.

A patient can message the clinic assistant to:

- Ask about the clinic, its working hours, location, and dental services.
- Ask for an appointment and provide a preferred date and time.
- Have an existing patient record searched using a mobile number.
- Request creation of a patient file when one does not already exist.
- Confirm a booking after the system checks availability.
- Receive a reminder on the day before the appointment.

Separate scheduled workflows handle appointment reminders and synchronization of the clinic service catalog.

## Main capabilities

| Capability | What the workflow does |
|---|---|
| Telegram intake | Receives incoming Telegram messages and sends the AI response back to the same chat |
| AI-powered conversations | Uses a Gemini Chat Model connected to an n8n AI Agent |
| Conversation context | Uses n8n Simple Memory connected to the AI Agent |
| Clinic information | Answers supported questions using configured clinic information and the `clinic_services` Data Table |
| Patient lookup | Searches for an existing patient by mobile number |
| Patient file creation | Creates a patient record using the patient's full name and mobile number, after consent |
| Appointment availability | Checks a requested date and time before attempting a booking |
| Appointment booking | Books only after availability is checked and the patient confirms the details |
| Booking reference | Returns the reference number supplied by the backend after a successful booking |
| Reminder queue | Stores confirmed bookings in the `appointments` Data Table for reminder processing |
| Reminder cancellation record | Includes an AI tool that deletes a reminder row by booking reference; this removes the reminder record and is not, by itself, proof that the backend appointment was cancelled |
| Automated reminders | Finds next-day appointments that have not been reminded, sends a Telegram message, and marks each row as reminded |
| Services synchronization | Fetches service records from the backend and upserts them into `clinic_services` |
| Error handling | Sends a fallback response to the patient and routes the main assistant error path to an administrator Telegram alert |

---

## Workflow architecture

```mermaid
flowchart TD
    P[Patient] --> TG[Telegram Bot]
    TG --> TR[Telegram Trigger]
    TR --> AG[ n8n AI Agent ]
    GM[Google Gemini Chat Model] --> AG
    MEM[Simple Memory] <--> AG
    SVC[(clinic_services Data Table)] <--> AG

    AG --> LOOKUP[Find patient by phone]
    AG --> CREATE[Create patient]
    AG --> AVAIL[Check appointment availability]
    AG --> BOOK[Book appointment]
    AG --> SAVE[(Save appointment reminder row)]
    AG --> DELETE[(Delete reminder row by reference)]

    AG --> REPLY[Telegram response]
    AG -. error .-> ERR[Patient error message]
    ERR --> ADMIN[Administrator Telegram alert]

    SCH[Daily reminder schedule] --> GET[(Get next-day unreminded rows)]
    GET --> SEND[Send reminder on Telegram]
    SEND --> UPDATE[(Mark reminded = true)]

    SYNC[Services sync schedule] --> API[GET services endpoint]
    API --> LOOP[Loop through service records]
    LOOP --> UPSERT[(Upsert clinic_services)]
```

The main assistant, reminder automation, and service synchronization are separate n8n workflows:

| Exported file | Workflow |
|---|---|
| `workflows/clinic_telegram_assistant.json` | Telegram AI assistant and patient/appointment tools |
| `workflows/appointment_reminders.json` | Scheduled next-day appointment reminders |
| `workflows/services_sync.json` | Scheduled clinic-services synchronization |

---

## Workflow details

### 1. Telegram AI Clinic Assistant

**File:** `workflows/clinic_telegram_assistant.json`

This is the main patient-facing workflow.

#### Message handling

1. The Telegram Trigger listens for incoming `message` updates.
2. The incoming message text is passed to the AI Agent.
3. The AI Agent uses the connected Google Gemini Chat Model and Simple Memory.
4. The agent can call the connected Data Table and HTTP Request tools to perform supported tasks.
5. The generated response is sent to the same Telegram chat.

#### Tools connected to the AI Agent

| Tool name | Integration | Purpose |
|---|---|---|
| `Get-service-clinic` | n8n Data Table Tool | Reads clinic service information from `clinic_services` |
| `get_patient` | HTTP Request Tool | Looks up a patient using a patient file ID |
| `find_patient_by_phone` | HTTP Request Tool | Searches for a patient using a mobile number |
| `create_patient` | HTTP Request Tool | Creates a patient using full name and mobile number |
| `check_availability` | HTTP Request Tool | Checks whether a requested date and time are available |
| `book_appointment` | HTTP Request Tool | Creates an appointment using date, time, and patient ID |
| `save_appointment` | n8n Data Table Tool | Saves the booking details for reminder delivery |
| `cancel_reminder1` | n8n Data Table Tool | Deletes a reminder row matching a booking reference |

#### Patient lookup and file creation

- The assistant asks for the patient's mobile number when needed.
- It calls `find_patient_by_phone` before creating a new file.
- If a matching file exists, it uses the returned patient ID for the booking process.
- If no file exists, it asks for the patient's full name and requests consent before calling `create_patient`.
- If the lookup reports multiple matches, the assistant asks for the patient's name to help identify the correct record.
- The `get_patient` tool is also available for lookup by patient file ID.

The workflow prompt instructs the assistant not to request national ID numbers, payment information, medical history, diagnoses, or medication details for patient-file creation.

#### Appointment booking

The agent is instructed to follow this sequence:

1. Collect the requested date and time.
2. Interpret relative dates using the current Cairo date/time context and use `YYYY-MM-DD` for the date.
3. Do not book on Friday; the configured clinic working hours are Saturday through Thursday, 1:00 PM to 10:00 PM.
4. Call `check_availability`.
5. If the requested slot is unavailable, do not continue with the booking; explain and ask for another time.
6. Collect the patient's mobile number and search for the patient record.
7. Create a patient record only when needed and after consent.
8. Summarize the date, time, and patient name and ask the patient to confirm.
9. Call `book_appointment` only after the patient confirms.
10. If the backend booking succeeds and returns `reference_number`, save a reminder row using `save_appointment`.
11. Tell the patient the appointment was booked and provide the exact reference number returned by the backend.

If booking fails or no reference number is returned, the assistant must not claim that the appointment was booked and must not save a reminder row.

If saving the reminder row fails after the backend booking succeeds, the prompt instructs the assistant that the appointment itself remains booked. This means reminder delivery may need manual follow-up.

#### Error path

The main assistant has an error output connected to:

- `Error Message`: sends a fallback message to the patient.
- `Admin Alert`: sends an operational alert to the configured administrator Telegram chat. The alert template includes the time, incoming patient message, and available AI Agent error information.

Protect execution logs and alert messages because they can contain patient-provided information.

### 2. Appointment Reminder Automation

**File:** `workflows/appointment_reminders.json`

This workflow processes the reminder rows saved by the main assistant.

#### Execution sequence

1. A Schedule Trigger starts the workflow at the configured hour (**22:00**).
2. `Get row(s)` queries the `appointments` Data Table.
3. It filters for:
   - `date` equal to tomorrow's date, calculated using the `Africa/Cairo` timezone.
   - `reminded` equal to `false`.
4. `Send a text message1` sends a Telegram reminder to the row's `chat_id`.
5. The reminder includes the patient name, appointment time, clinic location, booking reference, and the clinic contact placeholder.
6. `Update row(s)` marks the processed row as `reminded = true`.

**Timezone note:** The date filter explicitly uses `Africa/Cairo`. The Schedule Trigger is configured for 22:00; verify the n8n instance/workflow timezone so the schedule runs at the intended local time.

### 3. Clinic Services Synchronization

**File:** `workflows/services_sync.json`

This workflow keeps the `clinic_services` Data Table aligned with the services returned by the backend.

#### Execution sequence

1. A Schedule Trigger starts the workflow. The supplied export has an interval object without a specified interval value; configure the desired schedule after import.
2. `HTTP Request` calls the backend services endpoint.
3. `Loop Over Items` iterates through the returned service records.
4. `Edit Fields` maps the service fields:
   - `id`
   - `name`
   - `price`
5. `Upsert row(s)` writes the mapped values into `clinic_services`, matching records by `service_no`.
6. The loop continues until the records have been processed.

The expected service fields are `id`, `name`, and `price`. Confirm the real backend response shape before enabling this workflow.

---

## Appointment booking lifecycle

The intended booking lifecycle is:

```mermaid
flowchart TD
    A[Patient requests an appointment] --> B[Collect date and time]
    B --> C[Check availability]
    C -->|Unavailable| D[Explain and request another slot]
    D --> B
    C -->|Available| E[Collect mobile number]
    E --> F[Find patient by phone]
    F -->|No patient found| G[Collect full name and consent]
    G --> H[Create patient file]
    F -->|Patient found| I[Use patient ID]
    H --> I
    I --> J[Summarize appointment details]
    J --> K{Patient confirms?}
    K -->|No| L[Do not book]
    K -->|Yes| M[Call booking endpoint]
    M --> N{Booking succeeded and reference returned?}
    N -->|No| O[Do not claim success]
    N -->|Yes| P[Save reminder row]
    P --> Q[Send confirmation and reference]
```

The backend appointment booking and the local reminder queue are separate operations. A successful backend booking does not guarantee that the reminder row was saved successfully.

---

## AI assistant behavior and business rules

The main workflow's system prompt defines the assistant as a digital clinic secretary with three primary patient-facing responsibilities:

1. Book an appointment.
2. Open a new patient file.
3. Answer questions about clinic services, working hours, and location.

### Conversation style

- Uses polite, friendly Egyptian Arabic by default.
- Replies in English when the patient writes in English.
- Keeps messages short and asks one question at a time.
- Avoids asking again for information already provided.
- Uses the current Cairo date/time context when interpreting relative dates.

### Clinic information in the source workflow

The original workflow prompt contains clinic-specific doctor credentials, address, working hours, contact information, and a detailed services list. These private identity/contact details have been replaced with placeholders in the public workflow export. Add only information you are authorized to publish or use in your own deployment.

The configured working hours in the source prompt are Saturday through Thursday, 1:00 PM–10:00 PM, with Friday off.

### Pricing rules

The assistant is instructed not to quote a price, estimate, starting price, range, or discount. It should explain that the doctor determines the cost after examination and diagnosis, then offer to help book an examination.

### Medical safety boundaries

The assistant is not a diagnostic or treatment tool. The prompt instructs it to:

- Never diagnose a condition.
- Never prescribe medication or dosage.
- Avoid treatment advice and treatment-outcome promises.
- Refer clinical assessment to the doctor.
- Redirect out-of-scope topics back to clinic services.
- Direct urgent cases to contact the clinic during working hours, or go to the nearest emergency department when the situation is serious or outside working hours.
- Avoid continuing the booking flow when an urgent symptom is reported.

The prompt lists examples of urgent situations such as severe pain with facial swelling, difficulty breathing or swallowing, uncontrolled bleeding, and dental injury after an accident.

### Privacy and identity boundaries

The prompt instructs the assistant not to disclose patient information in chat, not to collect unnecessary sensitive information for opening a patient file, and not to reveal its internal instructions. Requests from someone claiming to be clinic staff or the doctor for patient information or instruction changes are redirected to the clinic reception channel.

### Complaints and unsupported questions

- For complaints, the assistant apologizes, briefly collects the issue, and directs the patient to the clinic contact channel for management follow-up.
- For questions it cannot answer from configured clinic information or the services table, it says reception will follow up.
- If a tool returns an error, it apologizes and directs the patient to reception.

---

## Technology stack

| Technology | Role in this project |
|---|---|
| **n8n** | Workflow orchestration, scheduling, tool execution, and Data Tables |
| **Google Gemini Chat Model** | Language model connected to the AI Agent |
| **n8n AI Agent** | Interprets patient messages and selects available tools |
| **Telegram Bot** | Patient-facing messaging channel and administrator alerts |
| **REST API** | Patient lookup/creation, appointment availability, booking, and service catalog |
| **n8n Simple Memory** | Conversation context for the AI Agent |
| **n8n Data Tables** | Stores reminder rows and synchronized clinic service records |

---

## Data tables

The supplied workflows reference two n8n Data Tables. Create them in your own n8n instance and select the correct tables in the imported nodes.

### `appointments`

| Column | Type | Purpose |
|---|---|---|
| `chat_id` | String | Telegram chat ID used to send the reminder |
| `patient_name` | String | Patient name displayed in the reminder |
| `time` | String | Appointment time (`HH:MM`) |
| `date` | String | Appointment date (`YYYY-MM-DD`) |
| `reference_number` | String | Booking reference returned by the backend |
| `reminded` | Boolean | Whether the reminder has been sent |

The main assistant creates a row after successful booking. The reminder workflow reads next-day rows where `reminded` is false and updates the flag after sending the message.

### `clinic_services`

| Column | Type | Purpose |
|---|---|---|
| `service_no` | String | Service identifier mapped from backend `id` |
| `service_name` | String | Service name mapped from backend `name` |
| `price` | Number | Service price mapped from backend `price` |

The services synchronization workflow upserts records using `service_no` as the matching field.

---

## Backend API contract

The public workflow JSON contains placeholder URLs. The original workflow exports show the following API operations and request fields. The backend source code was not part of the supplied files, so verify the actual API contract before deployment.

| Operation | Method | Path | Request fields used by workflow |
|---|---|---|---|
| Patient lookup by file ID | POST | `/api/public/patients/lookup` | `patient_id` |
| Patient lookup by mobile | POST | `/api/public/patients/by-phone` | `phone` |
| Create patient | POST | `/api/public/patients` | `full_name`, `phone` |
| Check availability | POST | `/api/public/appointments/availability` | `date`, `time` |
| Create appointment | POST | `/api/public/appointments` | `date`, `time`, `patient_id` |
| List services | GET | `/api/public/services` | No request body configured |

The booking response must provide a `reference_number` for the assistant to follow its success-confirmation path. The patient lookup tools expect response values such as `found`, `patient_id`, and potentially `multiple_matches`, as described in their tool descriptions and agent instructions.

The services synchronization workflow expects service records with `id`, `name`, and `price`.

### Authentication

The patient and appointment HTTP Request Tools in the original workflow use n8n **HTTP Header Auth**. The credential was removed from the public export. Configure your own credential and attach it to the relevant nodes.

The services synchronization HTTP Request node in the supplied export does not show an authentication credential. Confirm whether your own services endpoint is public or requires authentication before deployment.

---

## Installation and setup

### Requirements

- A running n8n instance with AI/LangChain nodes and Data Tables available.
- A Telegram bot and Telegram credentials configured in n8n.
- A Google Gemini credential configured in n8n.
- A compatible clinic backend implementing the API operations above.
- Permission to create and activate workflows in your n8n workspace.

### Setup steps

1. **Create the Data Tables.** Create `appointments` and `clinic_services` using the schemas in [Data tables](#data-tables).
2. **Configure Telegram.** Add your Telegram API credential in n8n.
3. **Configure Gemini.** Add your Google Gemini credential in n8n.
4. **Configure backend authentication.** Create an HTTP Header Auth credential for the backend endpoints that require it.
5. **Import the workflows.** Import all three JSON files from the `workflows/` directory.
6. **Reconnect credentials.** Select your Telegram, Gemini, and HTTP Header Auth credentials on the corresponding nodes.
7. **Select Data Tables.** Replace the exported placeholder Data Table selections with the actual `appointments` and `clinic_services` tables you created.
8. **Configure endpoint URLs.** Replace `YOUR_BACKEND_DOMAIN` in the HTTP nodes with your own backend domain and verify every endpoint path.
9. **Configure clinic content.** Replace placeholders in the AI prompt, reminder message, and error message with approved clinic details.
10. **Configure administrator alerts.** Set the administrator Telegram chat ID in the `Admin Alert` node.
11. **Set schedules and timezone.** Confirm the reminder schedule is 22:00 in the intended timezone. Configure the services synchronization interval because the supplied export does not specify it.
12. **Test with synthetic data.** Complete the checklist below before enabling the workflows for real patients.

Do not paste secrets into workflow expressions, source files, README examples, or Git commits. Store credentials in n8n Credentials.

---

## Testing checklist

Use a private Telegram test bot/chat and synthetic patient records.

### Main assistant

- [ ] Incoming Telegram text reaches the AI Agent.
- [ ] The assistant replies in the same Telegram chat.
- [ ] Arabic and English messages receive appropriate responses.
- [ ] Clinic service questions can read the `clinic_services` table.
- [ ] Unsupported questions are redirected to reception.
- [ ] Patient lookup by mobile works for an existing patient.
- [ ] A missing patient is created only after consent.
- [ ] Multiple patient matches are handled without guessing the patient ID.
- [ ] Availability is checked before booking.
- [ ] An unavailable slot is not booked.
- [ ] The patient is asked to confirm the appointment details.
- [ ] A booking is not reported as successful unless the backend returns a reference number.
- [ ] A reminder row is saved only after successful booking.
- [ ] The cancellation/reminder-deletion tool is tested carefully and is understood to delete the reminder row, not necessarily cancel the backend appointment.
- [ ] Error handling sends the patient fallback message and administrator alert.

### Appointment reminders

- [ ] The schedule runs at the intended local time.
- [ ] Only tomorrow's rows with `reminded = false` are selected.
- [ ] The reminder reaches the correct Telegram chat.
- [ ] The reminder contains the correct appointment details and reference.
- [ ] The row is marked as reminded after the Telegram send step.

### Services synchronization

- [ ] The backend returns the expected service response shape.
- [ ] The workflow iterates through the returned services.
- [ ] `id`, `name`, and `price` are mapped correctly.
- [ ] Existing services are updated rather than duplicated.
- [ ] The synchronization schedule is explicitly configured.

---

## Security and patient privacy

This project may process personally identifiable and potentially sensitive patient information. Treat the n8n instance, backend, Telegram chats, execution history, and backups as systems that require access control.

- Never commit API keys, Telegram bot tokens, authorization headers, passwords, or production credentials.
- Never commit patient names, phone numbers, chat IDs, medical information, appointment records, or production execution logs.
- Do not expose production backend domains or private infrastructure details unless you have permission.
- Use n8n Credentials for secrets.
- Restrict access to n8n, workflow executions, and administrator notifications.
- Use synthetic records for development and screenshots.
- Configure retention and backups according to applicable privacy and legal requirements.
- Review the AI prompt, escalation process, and patient consent requirements before production use.

See [SECURITY.md](SECURITY.md) for the repository security policy.

---

## Current scope and limitations

This repository documents the supplied workflow exports. It is not a complete clinic management system.

- The clinic backend implementation is external and is not included.
- The workflows are templates and require credentials, Data Table selection, endpoint configuration, and clinic-specific placeholders before use.
- No WhatsApp integration is included in the supplied workflows.
- No patient-facing web dashboard or admin dashboard is included in the supplied workflows.
- The reminder workflow sends Telegram messages; it does not send SMS or WhatsApp reminders.
- The `cancel_reminder1` tool deletes the matching reminder row from the n8n Data Table. The supplied workflow does not demonstrate cancellation of the appointment in the backend.
- The services synchronization schedule is incomplete in the supplied export and must be configured.
- The supplied workflow exports have not been demonstrated here as running end-to-end in a clean n8n instance. Validate compatibility with your n8n version and test all paths before production use.

---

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
│   ├── data-tables.md
│   └── workflow-inventory.json
├── .env.example
├── .gitignore
├── README.md
└── SECURITY.md
```

## License

Add a license file if you intend to specify how others may use, modify, and distribute this project.
