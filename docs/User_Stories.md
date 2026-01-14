# User Stories — Backlog (MVP)

## P0 — Must Have (Launch)

### US-01: View available appointments
**As a patient**, I want to view available time slots for a provider, **so that** I can book without calling.

**Acceptance Criteria**
- Shows only future time slots
- Shows provider name + available times
- Does not show unavailable slots

---

### US-02: Book an appointment
**As a patient**, I want to book a selected time slot, **so that** my appointment is confirmed.

**Acceptance Criteria**
- Required fields: name, email (phone optional)
- Prevents double booking
- Shows confirmation screen with appointment details

---

### US-03: Receive confirmation notification
**As a patient**, I want a confirmation message after booking, **so that** I know it worked.

**Acceptance Criteria**
- Confirmation includes provider, date/time, and clinic contact
- Sent immediately after successful booking

---

### US-04: Staff manage appointment slots
**As front desk staff**, I want to create and disable time slots, **so that** availability stays accurate.

**Acceptance Criteria**
- Staff can add slots for a selected date/provider
- Staff can disable slots (no longer bookable)
- Slot changes are logged (who/what/when)

---

## P1 — Should Have (Next Release)

### US-05: Appointment reminders
**As a patient**, I want a reminder before my visit, **so that** I don’t forget.

**Acceptance Criteria**
- Sends reminder 24 hours before appointment
- Includes cancel/reschedule instructions (link can be placeholder)

---

### US-06: Staff cancel appointment
**As staff**, I want to cancel an appointment, **so that** I can handle changes quickly.

**Acceptance Criteria**
- Appointment status changes to cancelled
- Patient gets a cancellation notification

---

## P2 — Could Have (Future)

### US-07: Patient reschedule
**As a patient**, I want to reschedule online, **so that** I can change my appointment without calling.

**Acceptance Criteria**
- Patient can select a new available slot
- Old slot becomes available again
- Change is logged
