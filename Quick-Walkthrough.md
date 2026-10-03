This page follows the end-to-end workflow described in the ClinicConnect project README and shows how the four portals work together.

## 1. Patient — Find a Clinic or Doctor

Start from the Patient portal and log in.

The patient can:

- Discover clinics by **State → City → Area**.
- Find a specialist by concern using the application's rule-based matching flow.
- Select a doctor and review available dates and slots.
- Choose an **in-person** appointment or an **online video** consultation where available.
- Book an appointment for themselves or a family member.

```text
Patient Login
     ↓
Find Clinic / Hospital
     ↓
Choose Doctor
     ↓
Choose Date + Available Slot
     ↓
Submit Appointment Request
```

## 2. Receptionist — Review the Appointment

The receptionist portal handles appointment requests and clinic-side scheduling.

The receptionist can:

- Open **Appointment Requests**.
- Review the patient's requested appointment.
- Check for live slot conflicts.
- Approve, reject, reschedule or cancel the request.
- Manage the OPD queue and tokens for walk-in patients.
- Manage waitlist entries and reminder-related workflows.

For the main booking flow, approve the appointment so it becomes available for the doctor workflow.

```text
Appointment Request
       ↓
Receptionist Review
       ↓
Slot Conflict Check
       ↓
Approve / Reschedule / Reject
       ↓
Confirmed Appointment
```

## 3. Doctor — Consultation Workflow

After the appointment is confirmed, the doctor can open the appointment from the Doctor portal.

The documented appointment lifecycle is:

```text
CONFIRMED
    ↓
CHECKED_IN
    ↓
IN_CONSULTATION
    ↓
COMPLETED
```

During consultation, the doctor can work with:

- Patient check-in and today's queue
- Vitals
- Diagnosis
- Prescription
- Drug-interaction warnings
- Voice-to-text notes
- Reusable note templates
- Patient history available within the documented access scope
- Online video consultation through the WebRTC flow
- Second-opinion requests

Once the consultation is finished, mark the appointment as **Completed**.

## 4. Receptionist — Billing and Payment

After consultation, return to the Receptionist portal and open the billing workflow.

The billing module supports:

- Invoice generation
- Line items
- Discounts
- GST
- Partial payments
- Insurance information

```text
Completed Consultation
        ↓
Generate Invoice
        ↓
Add Line Items / Discount / GST
        ↓
Record Payment
        ↓
Payment Recorded
```

## 5. Patient — Receipt and Follow-up

The patient can then open the payment/receipt area and review the completed transaction.

The documented patient features include:

- Printable receipts
- Payments
- Insurance policies
- Prescriptions
- Medicine reminders
- Health timeline
- Care checklist
- Feedback

The basic documented flow ends with the patient viewing or printing the receipt and leaving feedback.

## 6. Optional Online Consultation

ClinicConnect also supports online video appointments.

```text
Patient Books Online Appointment
              ↓
Receptionist Confirms
              ↓
Doctor Opens Appointment
              ↓
Video Consultation
              ↓
Consultation Notes / Prescription
              ↓
Billing / Follow-up
```

The project uses **WebRTC with STUN** for the video consultation flow. The README notes that video currently uses STUN only and HTTP long-poll signalling.

## 7. Waitlist and Recurring Appointments

For supported appointment flows, patients can use:

- Recurring appointments
- Waitlist registration
- Auto-notification when a slot becomes available
- One-click slot claiming

These features extend the normal booking workflow without changing the main patient → receptionist → doctor lifecycle.

## 8. Admin Workflow

The Admin portal provides platform-level management rather than the normal patient consultation flow.

Admin capabilities documented by the project include:

- Clinic and doctor onboarding applications
- Document verification and expiry alerts
- Analytics and forecasting
- Doctor performance and productivity information
- Healthcare map
- Staff management
- Fine-grained permissions
- Alert centre
- Read-only audit log viewer
- Admin AI assistant

## 9. Complete End-to-End Flow

```text
┌──────────────────────────────────────────────────────────┐
│                    CLINICCONNECT FLOW                    │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  PATIENT                                                 │
│  Login → Find Clinic → Select Doctor → Select Slot       │
│                     ↓                                    │
│              Appointment Request                         │
│                     ↓                                    │
│  RECEPTIONIST                                             │
│  Review → Conflict Check → Approve                       │
│                     ↓                                    │
│  DOCTOR                                                  │
│  Check-in → Vitals → Diagnosis → Prescription            │
│                     ↓                                    │
│              Appointment Completed                       │
│                     ↓                                    │
│  RECEPTIONIST                                             │
│  Invoice → Payment                                       │
│                     ↓                                    │
│  PATIENT                                                 │
│  Receipt → Feedback → Follow-up                          │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

## Related Documentation

- [Features](Features) — detailed platform capabilities
- [Roles and Access](Roles-and-Access) — portal responsibilities
- [API Overview](API-Overview) — backend API areas
- [Architecture](Architecture) — system structure
- [Setup and Installation](Setup-and-Installation) — local development setup
