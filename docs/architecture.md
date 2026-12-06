# Architecture

## High-level flow

```mermaid
flowchart TD
    A[Patient sends Telegram message] --> B[Telegram Trigger]
    B --> C[AI Agent]
    C <--> D[Gemini Chat Model]
    C <--> E[Conversation Memory]
    C <--> F[Clinic Services Data Table]
    C <--> G[Clinic Backend Tools]
    G --> G1[Check availability]
    G --> G2[Find or create patient]
    G --> G3[Book appointment]
    C --> H[Save booking for reminder]
    C --> I[Telegram response]
    C --> J[Error path and admin alert]

    K[Daily reminder schedule] --> L[Get tomorrow's unreminded appointments]
    L --> M[Send Telegram reminder]
    M --> N[Mark row as reminded]

    O[Services sync schedule] --> P[Fetch backend services]
    P --> Q[Loop through services]
    Q --> R[Upsert clinic_services table]
```

## Main assistant: booking sequence

1. Collect the requested date and time.
2. Check availability through the backend.
3. If unavailable, stop the booking flow and ask the patient for another time.
4. Ask for the phone number and look up the patient.
5. If no patient record exists, collect the full name and create a record only after confirmation.
6. Summarize the appointment details and ask the patient to confirm.
7. Book the appointment.
8. Only after a successful booking response containing a reference number, save the reminder record.
9. Confirm the booking to the patient using the backend's returned reference number.

The LLM instructions in the workflow include boundaries for medical questions, urgent symptoms, pricing questions, and out-of-scope conversations. Review and customize these instructions for the clinic before use.

## Reminder workflow

The reminder workflow runs on a daily schedule, retrieves rows for the following day where `reminded` is false, sends a Telegram message to the stored `chat_id`, and marks the row as reminded.

**Check the schedule timezone in your n8n instance.** The original workflow's schedule is configured for 22:00; the reminder date expression uses the `Africa/Cairo` timezone.

## Services synchronization

The sync workflow fetches the service catalog from the backend, loops through returned records, maps `id`, `name`, and `price`, then upserts by `service_no`.

Ensure the backend response has those fields or update the mapping nodes to match your API response.
