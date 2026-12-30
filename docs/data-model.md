# Data Model

This model covers the MVP business rules (BR01 to BR40). It shows the main fields of each entity, not the final schema. Types, indexes and migrations will come with the code.

## Design decisions

- **One clinic, one set of records.** Every table except `BUSINESS` has a `business_id`, even when it could be derived from a parent, so every query can filter by clinic. A person or dentist who works with two clinics has a separate record in each.
- **Contact and patient are separate (BR16).** `CONTACT_PATIENT` links them. A contact can book for several patients, and a patient can have several contacts. A legal guardian's data (BR21) is stored in `CONTACT`.
- **Slots are computed, not stored.** Available slots come from `WEEKLY_HOURS`, `EXTRA_HOURS`, `TIME_OFF`, `SLOT_HOLD` and `APPOINTMENT`.
- **History is kept as new rows.** Privacy notice acceptances (BR28) and appointment changes (BR12) are never overwritten.

## Diagram

```mermaid
erDiagram
    BUSINESS ||--o{ DENTIST : has
    BUSINESS ||--o{ STAFF_USER : has
    BUSINESS ||--o{ CONTACT : has
    BUSINESS ||--o{ PATIENT : has
    BUSINESS ||--o{ PRIVACY_NOTICE : publishes
    DENTIST ||--o{ WEEKLY_HOURS : "works on"
    DENTIST ||--o{ TIME_OFF : "is away on"
    DENTIST ||--o{ EXTRA_HOURS : "also works on"
    CONTACT ||--o{ CONTACT_PATIENT : has
    PATIENT ||--|{ CONTACT_PATIENT : has
    PATIENT ||--o{ REGISTRATION_LINK : "completed through"
    CONTACT ||--o{ REGISTRATION_LINK : receives
    CONTACT ||--o{ NOTICE_ACCEPTANCE : gives
    PRIVACY_NOTICE ||--o{ NOTICE_ACCEPTANCE : "is accepted in"
    CONTACT ||--o{ CONVERSATION : starts
    CONVERSATION ||--o| SLOT_HOLD : holds
    DENTIST ||--o{ SLOT_HOLD : "is held for"
    PATIENT ||--o{ APPOINTMENT : receives
    CONTACT ||--o{ APPOINTMENT : "booked by"
    DENTIST ||--o{ APPOINTMENT : attends
    APPOINTMENT ||--o{ APPOINTMENT_CHANGE : "changed by"
    CONTACT |o--o{ APPOINTMENT_CHANGE : makes
    STAFF_USER |o--o{ APPOINTMENT_CHANGE : makes
    APPOINTMENT ||--o| PAYMENT_PROOF : "has, if urgent"
    STAFF_USER |o--o{ PAYMENT_PROOF : decides

    BUSINESS {
        uuid id PK
        text name
        text timezone "for example America/Sao_Paulo"
    }
    DENTIST {
        uuid id PK
        uuid business_id FK
        text full_name
        int appointment_minutes "default 60 (BR40)"
        bool active
    }
    STAFF_USER {
        uuid id PK
        uuid business_id FK
        text full_name
        text email UK "used to sign in"
        bool active
    }
    WEEKLY_HOURS {
        uuid id PK
        uuid business_id FK
        uuid dentist_id FK
        int weekday "1 = Monday (ISO 8601)"
        time start_time
        time end_time
    }
    TIME_OFF {
        uuid id PK
        uuid business_id FK
        uuid dentist_id FK
        date start_date
        date end_date
        text reason "for example vacation"
    }
    EXTRA_HOURS {
        uuid id PK
        uuid business_id FK
        uuid dentist_id FK
        date work_date
        time start_time
        time end_time
    }
    CONTACT {
        uuid id PK
        uuid business_id FK
        text whatsapp_number "unique per clinic"
        text full_name "set when booking for a minor (BR21)"
        date birth_date "set when booking for a minor (BR21)"
        text sex "set when booking for a minor (BR21)"
        text cpf "set when booking for a minor (BR21)"
        timestamptz created_at
    }
    PATIENT {
        uuid id PK
        uuid business_id FK
        text full_name
        date birth_date
        text sex "male or female"
        text cpf "unique per clinic, set at registration"
        text email "optional"
        text address "optional"
        text accessibility_needs "optional, sensitive (BR22)"
        text emergency_contact_name "optional"
        text emergency_contact_phone "optional"
        text emergency_contact_relationship "optional"
    }
    CONTACT_PATIENT {
        uuid business_id FK
        uuid contact_id PK, FK
        uuid patient_id PK, FK
        text relationship "self, parent or legal_guardian"
        timestamptz consent_at "required for a minor (BR17)"
    }
    REGISTRATION_LINK {
        uuid id PK
        uuid business_id FK
        uuid patient_id FK
        uuid contact_id FK
        text token_hash UK "the token itself is never stored"
        timestamptz expires_at "48 hours (BR19)"
        timestamptz used_at
    }
    PRIVACY_NOTICE {
        uuid id PK
        uuid business_id FK
        int version "unique per clinic"
        text body
        timestamptz published_at
    }
    NOTICE_ACCEPTANCE {
        uuid id PK
        uuid business_id FK
        uuid contact_id FK
        uuid privacy_notice_id FK
        timestamptz accepted_at
    }
    CONVERSATION {
        uuid id PK
        uuid business_id FK
        uuid contact_id FK
        text status "open, closed or not_completed"
        timestamptz last_contact_message_at "BR25"
        timestamptz started_at
        timestamptz closed_at
    }
    SLOT_HOLD {
        uuid id PK
        uuid business_id FK
        uuid conversation_id FK, UK "one hold per conversation (BR05)"
        uuid dentist_id FK
        timestamptz starts_at
        timestamptz ends_at
        timestamptz expires_at
    }
    APPOINTMENT {
        uuid id PK
        uuid business_id FK
        uuid patient_id FK
        uuid dentist_id FK
        uuid booked_by_contact_id FK
        timestamptz starts_at
        timestamptz ends_at
        text status "confirmed, pending_verification, needs_rescheduling or canceled"
        bool is_urgent
        timestamptz reminder_sent_at "BR38"
        timestamptz attendance_confirmed_at "BR38"
    }
    APPOINTMENT_CHANGE {
        uuid id PK
        uuid business_id FK
        uuid appointment_id FK
        text change_type "canceled or rescheduled"
        uuid changed_by_contact_id FK "empty if a staff user made it"
        uuid changed_by_staff_id FK "empty if a contact made it"
        timestamptz previous_starts_at
        timestamptz changed_at
        bool is_late "BR14"
    }
    PAYMENT_PROOF {
        uuid id PK
        uuid business_id FK
        uuid appointment_id FK, UK
        numeric amount
        text file_key "empty after deletion (BR39)"
        timestamptz sent_at
        text decision "pending, approved or rejected"
        uuid decided_by_staff_id FK
        timestamptz decided_at
        timestamptz file_deleted_at
    }
```

## Clinic settings

Each clinic can change these values. They are stored in `BUSINESS`, except the appointment duration, which is stored in `DENTIST`.

| Setting                                      | Default              | Rule |
| -------------------------------------------- | -------------------- | ---- |
| Slot hold time                               | 10 minutes           | BR03 |
| Recommended minimum notice                   | 48 hours             | BR13 |
| Contact data retention                       | 30 days              | BR23 |
| Inactivity warning / closing                 | 30 minutes / 2 hours | BR25 |
| Urgent fee                                   | none                 | BR30 |
| WhatsApp number for clinic alerts            | none                 | BR32 |
| Verification reminder                        | 1 hour               | BR33 |
| Reply time after a block                     | 24 hours             | BR37 |
| Reminder before the appointment / reply time | 24 hours / 12 hours  | BR38 |
| Payment proof retention                      | 30 days              | BR39 |
| Appointment duration, per dentist            | 1 hour               | BR40 |

## Key constraints

- A dentist's appointments that are not canceled never overlap (BR01). PostgreSQL can enforce this with an exclusion constraint.
- Active holds of one dentist never overlap, and a held slot cannot be booked by someone else (BR09).
- `cpf` and `whatsapp_number` are unique within a clinic, not across clinics.
- Every link between two records stays inside one clinic: both sides have the same `business_id`.
- `NOTICE_ACCEPTANCE` and `APPOINTMENT_CHANGE` rows are only inserted, never updated.

## Known limitations

- The system does not detect a dentist's conflicts across clinics (BR01).
- When a legal guardian is also a patient, their data is stored in both `CONTACT` and `PATIENT`.

## Planned evolution

- **Duration per procedure.** Clinics often set the duration by procedure. A future `PROCEDURE` entity will hold a name and a duration, and `APPOINTMENT` will get an optional `procedure_id`. The dentist's duration stays as the fallback, for example for a first appointment. Appointments already store their own `starts_at` and `ends_at`, so existing appointments do not change.
