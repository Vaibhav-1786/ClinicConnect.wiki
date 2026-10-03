ClinicConnect defines four main portals/roles:

## Patient
Accesses clinic discovery, appointments, family bookings, health information, prescriptions, payments, insurance, reminders, second opinions and patient-facing assistance.

## Receptionist
Handles appointment requests, OPD/walk-in queues, billing, notifications, waitlists and related operational workflows. Access can be scoped to doctors or departments.

## Doctor
Manages availability, appointments, vitals, diagnosis, prescriptions, notes, patient history within the documented treatment scope, video consultations and second opinions.

## Admin
Manages onboarding, staff, permissions, analytics, alerts and audit-log viewing.

## Access model

The README states that JWT authentication and role checks are enforced both on the server and in the UI. Access is also scoped by clinic, patient and appointment where applicable.
