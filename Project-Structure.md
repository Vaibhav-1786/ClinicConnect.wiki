```text
ClinicConnect-main/
├── backend/
│   ├── app/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── schemas/
│   │   ├── services/
│   │   └── utils/
│   ├── config.py
│   ├── run.py
│   ├── seed_demo.py
│   └── requirements.txt
├── database/
│   ├── schema.sql
│   ├── seed.sql
│   └── migration_001 ... migration_018 .sql
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── context/
│   │   ├── i18n/
│   │   └── services/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
├── .env.example
├── SECURITY.md
└── LICENSE
```

The supplied README describes roughly 50 Flask route blueprints. The actual archive contains route modules for authentication, appointments, availability, billing, clinical workflows, admin functions, notifications, patient journeys, video consultation and more.
