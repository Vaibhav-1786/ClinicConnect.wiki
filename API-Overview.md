Protected endpoints require an `Authorization: Bearer <jwt>` header. API responses are JSON; the README documents `{"error": "..."}` for failures.

## Documented base areas

| Area | Base path |
|---|---|
| Auth, 2FA, recovery, language | `/api/auth/*` |
| Locations, clinics, doctors, availability | `/api/locations`, `/api/clinics`, `/api/doctors` |
| Appointments, recurring, waitlist, family | `/api/appointments`, `/api/patient/*` |
| Prescriptions, medicines, vitals, notes | `/api/prescriptions`, `/api/medicines`, `/api/vitals`, `/api/doctor/*` |
| Billing and insurance | `/api/invoices`, `/api/payments`, `/api/patient/insurance` |
| Queue, notifications, search | `/api/opd`, `/api/receptionist/*`, `/api/search` |
| Video consultation | `/api/video/*` |
| Admin, analytics, staff, permissions | `/api/admin/*` |
| AI assistant | `/api/ai`, `/api/admin/ai` |
| Health check | `GET /api/health` |

## Route modules present in the supplied archive

### Auth & identity

`auth.py`, `two_factor.py`, `profiles.py`, `public_profiles.py`, `family.py`

### Scheduling & appointments

`appointments.py`, `availability.py`, `recurring.py`, `waitlist.py`, `reminders.py`, `reminder_escalation.py`

### Clinical & patient care

`clinical.py`, `care_checklist.py`, `doctor_notes.py`, `health_timeline.py`, `medicines.py`, `prescriptions.py`, `vitals.py`, `patient_360.py`, `patient_journey.py`, `patient_hospitals.py`, `second_opinion.py`, `sos.py`

### Clinic & staff

`clinics.py`, `locations.py`, `staff.py`, `doctor_org.py`, `receptionist_access.py`, `permissions_admin.py`

### Billing & insurance

`billing.py`, `insurance.py`

### Communication

`messages.py`, `notifications.py`, `bulk_notifications.py`

### Admin & analytics

`admin.py`, `admin_alerts.py`, `admin_analytics.py`, `admin_matching.py`, `admin_scoring.py`, `admin_workflow.py`

### AI & routing

`ai.py`, `ai_admin.py`, `specialist_routing.py`, `triage.py`, `search.py`

### Video

`video_consultation.py`

The complete endpoint definitions should be read from the corresponding files under `backend/app/routes/`; this Wiki does not invent endpoint methods or parameters that are not documented in the supplied project.
