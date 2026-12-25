# Business Rules

Each rule has a permanent ID, so use cases, tests and code can refer to it.
IDs are never reused.

## Terms

A time slot is in one of three states:

- **Available:** not held and not booked.
- **Held:** reserved for one conversation for a limited time.
- **Booked:** has a confirmed appointment.

## Scheduling

- **BR01:** A dentist cannot have two appointments that overlap in time.
- **BR02:** The system offers only available slots within the dentist's
  working days and hours.

## Slot hold

- **BR03:** When a patient chooses a slot, the system holds it for a limited
  time and tells the patient the time limit. The default is 10 minutes, and
  each clinic can change it.
- **BR04:** If the patient does not confirm in time, the slot becomes
  available again.
- **BR05:** A conversation can hold only one slot at a time. Choosing another
  slot releases the previous one.
- **BR08:** A late confirmation is accepted only if the slot is still
  available. If it is held or booked by someone else, the system offers
  other slots.
- **BR09:** If a patient asks for a slot held by someone else, the system
  says that it is temporarily held, shows the remaining time and offers other
  slots. It never reveals who holds it.

## Clinic

- **BR06:** The clinic chooses whether to keep its current WhatsApp number or
  use a new one.
- **BR07:** If the assistant fails, the system alerts someone at the clinic,
  who contacts the patient.
