# WorkPulse Installation Guide

## Backend

```powershell
cd backend
py -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Set `DATABASE_URL`, `JWT_SECRET_KEY`, `CORS_ORIGINS`, `FRONTEND_BASE_URL`, SMTP values and optional Redis settings in `.env`. Do not commit `.env`.

Initialize or upgrade the database:

```powershell
py -m flask --app app db upgrade
```

Run locally:

```powershell
py app.py
```

The backend listens on port 5000.

## Frontend

```powershell
cd frontend
npm.cmd ci
npm.cmd run dev -- --host 127.0.0.1
```

Configure `VITE_API_URL` as needed from `frontend/.env.example`.

## Tests

```powershell
cd backend
py -m unittest discover -s tests -v
cd ..\frontend
npm.cmd run lint
npm.cmd run build
```
