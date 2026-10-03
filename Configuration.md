Copy the root `.env.example` to `.env`.

| Variable | Purpose |
|---|---|
| `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_NAME`, `DATABASE_USER`, `DATABASE_PASSWORD` | MySQL connection |
| `JWT_SECRET`, `JWT_EXPIRES_HOURS` | JWT signing and lifetime |
| `FLASK_ENV` | Environment mode |
| `CORS_ORIGIN`, `FRONTEND_URL` | Allowed origin and email-link base |
| `UPLOAD_FOLDER` | Uploaded document location |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` | Recovery/OTP email |
| `OPENROUTER_API_KEY`, `OPENROUTER_MODEL` | Optional AI assistant |
| `GOOGLE_CLIENT_ID` | Optional Google Sign-In backend client ID |

Frontend configuration uses `VITE_GOOGLE_CLIENT_ID`. This is a public OAuth client ID, not a client secret.

Do not commit `.env`, API keys, SMTP passwords or real patient data.