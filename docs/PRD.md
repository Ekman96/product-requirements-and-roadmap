# PRD — Clinic Appointment Scheduling (MVP)

## 1. Background / Problem
Many small-to-mid clinics rely on phone calls for appointment scheduling. This creates:
- long hold times and missed calls
- manual scheduling errors and double bookings
- higher no-show rates due to inconsistent reminders

## 2. Goal
Deliver a simple online scheduling experience that reduces staff workload and improves patient booking completion.

## 3. Target Users
1. **Patients** — want quick booking without calling
2. **Front Desk Staff** — want fewer calls and fewer scheduling mistakes
3. **Clinic Admin/Manager** — wants visibility into scheduling volume and no-show trends

## 4. Success Criteria (High-Level)
- Patients can book an appointment in under 2 minutes
- Reduced inbound scheduling calls
- No-show rate decreases via reminders

## 5. Scope
### In Scope (MVP)
- Patient appointment booking (web)
- Provider availability calendar (read-only for patients)
- Basic appointment confirmation
- Reminder notifications (email or placeholder)
- Admin view for staff to manage available time slots

### Out of Scope (MVP)
- Insurance verification
- Telehealth/video
- Complex multi-location scheduling
- Payments

## 6. Assumptions
- Clinic provides working hours and provider schedules
- Appointment slots are 15/30 minutes
- Patients can receive email (SMS can be Phase 2)

## 7. Functional Requirements (MVP)
### Booking
- Patient can select provider, date, and available time slot
- System prevents double-booking
- Patient receives confirmation after booking

### Admin Slot Management
- Staff can create, update, and disable appointment slots
- Staff can cancel an appointment (patient gets notification)

### Notifications
- Confirmation is sent immediately after booking
- Reminder is sent 24 hours before appointment (configurable later)

## 8. Non-Functional Requirements
- Basic privacy and secure access for staff
- Reliability: booking should not fail silently
- Simple audit log for schedule changes (who/what/when)

## 9. Risks & Mitigations
- **Risk:** inaccurate availability → double booking  
  **Mitigation:** lock slots during booking + validate before confirm
- **Risk:** reminders add complexity  
  **Mitigation:** start with email reminders; add SMS later

## 10. Open Questions
- Should rescheduling be allowed in MVP?
- What is the minimum staff permission model needed?
- Should we support multiple providers in MVP or start with one?
