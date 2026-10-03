ClinicConnect is split into a React/Vite frontend, Flask API backend and MySQL database.

```text
Browser / PWA
     │
     ▼
React + Vite frontend
     │ Axios / JSON
     ▼
Flask 3 REST API
     │
     ├── JWT + role/permission checks
     ├── Route blueprints
     ├── Services
     └── MySQL connection utilities
             │
             ▼
          MySQL
```

External integrations include Google Sign-In, SMTP, OpenRouter and WebRTC/STUN.

## Main backend layers

- `routes/`: Flask blueprints for API areas
- `services/`: reusable business services such as slots, matching, forecasting, risk and alerts
- `utils/`: database, JWT/authentication, permissions and helper utilities
- `config.py`: environment-driven configuration
- `run.py`: development server entry point

## Appointment lifecycle

The documented doctor workflow uses:

`CONFIRMED → CHECKED_IN → IN_CONSULTATION → COMPLETED`

Double-booking protection is implemented with row locks plus a database-level unique key.
