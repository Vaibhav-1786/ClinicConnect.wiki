ClinicConnect handles sensitive health-related data, including patient records, prescriptions, vitals and insurance details.

## Implemented controls

- Werkzeug password hashing
- JWT authentication and server-side role checks
- Optional OTP-based two-factor authentication
- Generic account-recovery responses to reduce account enumeration
- Clinic/patient/appointment scoped access
- Database protection against double booking
- Restricted and renamed file uploads served through authorized APIs
- Admin-only read-only audit log viewer
- CORS restriction through `CORS_ORIGIN`

## Production checklist

- Set a long random `JWT_SECRET`
- Set `FLASK_ENV=production`
- Use a production WSGI server behind HTTPS instead of the development server
- Configure production CORS and frontend URLs
- Configure SMTP
- Remove/change development demo accounts
- Use a least-privilege MySQL account
- Keep uploads outside the public web root
- Add rate limiting for login, OTP and recovery endpoints
- Keep `.env` and API keys out of version control
- Review applicable health-data regulations before storing real patient data

See the repository's `SECURITY.md` for the full project security policy.
