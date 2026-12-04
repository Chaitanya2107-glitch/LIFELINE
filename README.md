# Lifeline

Lifeline is an AI-assisted medical records platform with portals for patients, doctors, and pharmacies. It turns uploaded medical reports into structured records and gives patients control over who can access them.

## What you can do

- **Patients** can review medical records, lab trends, medications, care plans, and visit summaries. They can request appointments, manage access requests, and ask Vitalis about their records.
- **Doctors** can upload reports, request access to patient records, and respond to appointment requests. The backend uses OCR and Groq to extract details such as lab values, medications, and follow-ups.
- **Pharmacists** can request patient consent, view prescriptions after approval, and record when they dispense medication.
- **Emergency access** lets a patient share a QR code that opens a limited emergency profile.

## Project layout

| Directory | Purpose |
| --- | --- |
| [`Lifeline-front/`](Lifeline-front/) | React, Vite, and Tailwind CSS web client |
| [`lifeline-backend/backend/`](lifeline-backend/backend/) | FastAPI service backed by Supabase PostgreSQL and Storage |
| [`lifeline-backend/backend/migrations/`](lifeline-backend/backend/migrations/) | SQL schema and migrations for Supabase |

## Run locally

Install Python 3.11 or newer, Node.js 24 with npm, and Tesseract OCR. On Windows, the backend looks for Tesseract at `C:\Program Files\Tesseract-OCR\tesseract.exe`. On other platforms, make `tesseract` available on your PATH.

### 1. Set up Supabase

1. Create an empty Supabase project for development.
2. In the Supabase SQL Editor, run migrations `001`, `005`, `006`, and `007` in that order. Migration `001` includes the schema changes from `002` through `004` for a fresh database. [SQL migrations](lifeline-backend/backend/migrations/)
3. Create a private Storage bucket named `medical-reports` for original report files.

### 2. Start the API

From the repository root, run these commands in PowerShell.

```powershell
cd lifeline-backend/backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Set `SUPABASE_URL`, `SUPABASE_KEY` (the server-side service role key), `JWT_SECRET_KEY` (a strong random secret), and `GROQ_API_KEY` in the backend `.env`. Keep this file local and use synthetic reports when developing. [Backend environment template](lifeline-backend/backend/.env.example)

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

The API runs on `http://localhost:8000`. Open [Swagger UI](http://localhost:8000/docs) to explore the API or [check API health](http://localhost:8000/health).

### 3. Start the frontend

Open another terminal at the repository root.

```powershell
cd Lifeline-front
npm ci
Copy-Item .env.local.example .env.local
npm run dev
```

Open [Lifeline](http://localhost:5173) and register in the portal you want to try. If the API runs on a different address, update `VITE_API_URL` in `.env.local`. If the frontend address changes, set `FRONTEND_BASE_URL` in the backend `.env` so emergency QR links point to it.

## More documentation

See the project reference for architecture, API routes, database schema, and workflow details. [Project reference](MASTER.md)
