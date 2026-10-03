## Prerequisites

- Python 3.10+
- Node.js 18+ and npm
- MySQL 8+

## 1. Clone and enter the project

```bash
git clone <repository-url>
cd ClinicConnect
```

## 2. Initialize the database

```bash
mysql -u root -p < database/schema.sql
for f in database/migration_*.sql; do
  mysql -u root -p clinic_management < "$f"
done
mysql -u root -p < database/seed.sql
```

On Windows PowerShell, apply the migration SQL files individually.

## 3. Configure and run the backend

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
# Windows: venv\Scripts\activate
pip install -r requirements.txt
cp ../.env.example ../.env
python seed_demo.py
python run.py
```

The development API is documented as `http://localhost:5000`.

## 4. Run the frontend

```bash
cd frontend
npm install
npm run dev
```

The Vite development server is documented as `http://localhost:5173` and proxies `/api` to the backend.

## 5. PWA preview

```bash
npm run build
npm run preview
```

The PWA/offline features are not active in the normal development mode according to the project README.
