# Business Rules

Each rule has a permanent ID, so use cases, tests and code can refer to it.
IDs are never reused.

## Terms

A time slot is in one of three states:

- **Available:** not held and not booked.
- **Held:** reserved for one conversation for a limited time.
- **Booked:** has an appointment, either confirmed or, for an urgent request,
pending verification.

**Authorized person:** the dentist or anyone acting on their behalf, such as a
receptionist, a manager or someone from finance.

## Scheduling

- **BR01:** A dentist cannot have two appointments that overlap in time at
  the same clinic.
- **BR02:** The system offers only available slots within the days and hours
  that the clinic sets for each dentist.
- **BR37:** If a new block overlaps booked appointments, the system lists them
  and asks the clinic to confirm before saving it. After confirmation, it
  sends each contact a message offering to reschedule or cancel. The
  appointment stays booked until the contact chooses or the clinic acts. If
  the contact does not reply within 24 hours, the system notifies the clinic.
  Each clinic can change this time.
- **BR40:** Each dentist has a fixed appointment duration, set by the clinic.
  The default is 1 hour.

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

## Cancellation and rescheduling

- **BR10:** A contact can cancel or reschedule only their own appointments,
  or those of a minor linked to them as a parent or legal guardian.
- **BR11:** Before canceling or rescheduling, the system shows the
  appointment details and asks for confirmation.
- **BR12:** The system records every cancellation and rescheduling with date,
  time and who made it, and notifies the clinic.
- **BR13:** The recommended minimum notice is 48 hours. Each clinic can change
  it or set no minimum.
- **BR14:** The system never refuses a cancellation or rescheduling because of
  short notice. It accepts the request, marks it as late and highlights it in
  the notification to the clinic.
- **BR15:** Canceling makes the slot available immediately. When rescheduling,
  the original slot is released only after the new one is confirmed.
- **BR36:** When a contact cancels or reschedules an appointment booked by
  another contact, the system also notifies the contact who booked it.

## Reminders

- **BR38:** 24 hours before an appointment, the system sends the contact a
  reminder and asks them to confirm. If the contact says they will not come,
  the system offers to reschedule or cancel. If there is no reply within
  12 hours, the system notifies the clinic. Appointments booked less than
  24 hours in advance get no reminder. Each clinic can change both times.

## Contacts and patients

- **BR16:** The contact is the person who chats on WhatsApp. The patient is
  the person who receives care. A contact can book only for themselves or for
  a minor (under 18) under their legal responsibility.
- **BR17:** To book for a minor, the contact must declare that they are a
  parent or legal guardian and give specific consent before the system
  collects the minor's data.

## Registration

- **BR18:** The secure link is used only to complete the registration. It
  cannot cancel or reschedule an appointment, and it never shows data that
  was already submitted.
- **BR19:** The link expires after 48 hours or once the registration is
  submitted. The contact can request a new one.
- **BR20:** An incomplete registration does not cancel the appointment. The
  clinic completes it at the visit.
- **BR21:** The registration collects:
  - Required: full name, date of birth, sex (male or female) and CPF.
  - Required for a minor: the legal guardian's data listed above, plus the
    minor's full name, date of birth and sex.
  - Optional: email, address, accessibility needs, and emergency contact
    (name, phone and relationship).
- **BR22:** The registration does not ask about health conditions.
  Accessibility needs are treated as sensitive data, visible only to clinic
  staff who need them.

## Conversation

- **BR25:** After 30 minutes without a reply, the system asks whether the
  contact wants to continue. After 2 hours without a reply, counted from the
  contact's last message, it closes the conversation. If there is no
  appointment, it marks the contact as "not completed" and notifies the
  clinic. Each clinic can change both times.
- **BR26:** A contact who returns later starts a new conversation. The system
  does not ask them to accept the privacy notice again if the notice has not
  changed and their data is still stored.

## Privacy

- **BR27:** Before collecting the name, the system sends a short privacy
  notice with a link to the full version and asks for acceptance.
- **BR28:** The system records the date, time and version of the privacy notice
  accepted. The notice says that the clinic may contact the person later.
- **BR23:** Contact data from a conversation that ends without an appointment
  is kept for 30 days by default. Each clinic can set a shorter or longer
  period. The privacy notice states the period in use.
- **BR24:** When the period ends, the system deletes the name and phone number
  and keeps only anonymous data for metrics. This does not apply to people who
  are already patients of the clinic.

## Urgent appointments

- **BR29:** The contact states that the appointment is urgent. The system does
  not assess severity or give medical advice.
- **BR30:** Each clinic decides whether to charge an urgent fee. If it does, the
  system states the amount and asks for proof of payment within the slot hold
  time (BR03). If it does not, the normal booking flow applies.
- **BR31:** Once the proof is sent, the slot becomes booked and the appointment
  is marked as "pending verification". The system tells the patient that the
  clinic will verify the payment. It never cancels the appointment
  automatically.
- **BR32:** The clinic is notified in its panel and by a short message to a
  WhatsApp number it chooses. The message contains no payment data. An
  authorized person signs in to the panel, checks the proof and approves or
  rejects the request. The system records who decided and when.
- **BR33:** If there is no decision within 1 hour, the panel shows a reminder
  that the verification is still pending. The reminder does not change the
  appointment. Each clinic can change this time.
- **BR34:** If there is a problem with the payment, an authorized person
  contacts the patient before deciding. The slot stays booked until then.
- **BR35:** Approving the request confirms the appointment, and the system
  notifies the patient. Rejecting it is final, cancels the appointment and
  makes the slot available.
- **BR39:** The system deletes the payment proof image 30 days after the
  approval or rejection. It keeps the amount, the date and who made the
  decision. Each clinic can change this period.

## Clinic

- **BR06:** The clinic chooses whether to keep its current WhatsApp number or
  use a new one.
- **BR07:** If the assistant fails, the system alerts someone at the clinic,
  who contacts the patient.
