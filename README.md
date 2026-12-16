# WorkPulse - Enterprise Workforce Management System

## Overview

WorkPulse is a role-scoped workforce management web application for employee administration, attendance, tasks, leave, daily reports, field activities, consent-based location sharing, recruitment, and performance reviews. It has no payroll or salary-management module.

Technology stack: React, Vite, Tailwind CSS, Recharts, Leaflet/OpenStreetMap, Flask, SQLAlchemy, Flask-JWT-Extended, Flask-SocketIO, PostgreSQL, Redis, Celery, Gunicorn, Docker Compose, and Nginx.

Project layout:

- `backend/` — Flask application, API modules, SQLAlchemy models, migrations, tests, and Celery tasks
- `frontend/` — React application, role-based routes, and Vite/Nginx configuration
- `docker-compose.yml` — PostgreSQL, Redis, API, frontend proxy, and Celery services
- `docs/` — architecture, API, schema, security, testing, and deployment documentation

See [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md), [docs/API_DOCUMENTATION.md](./docs/API_DOCUMENTATION.md), [docs/DATABASE_SCHEMA.md](./docs/DATABASE_SCHEMA.md), [docs/SECURITY.md](./docs/SECURITY.md), [docs/TESTING_REPORT.md](./docs/TESTING_REPORT.md), and [docs/DEPLOYMENT_GUIDE.md](./docs/DEPLOYMENT_GUIDE.md).

## Phase 15 handover

Phase 15 adds auth rate limiting, baseline security headers, production HSTS, configured CORS enforcement, migration startup guarding, a security regression, and complete handover reports. The final audit is [FINAL_PROJECT_AUDIT.md](./FINAL_PROJECT_AUDIT.md). Setup and deployment details are in [INSTALLATION_GUIDE.md](./INSTALLATION_GUIDE.md), [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md), and [DATABASE_BACKUP_GUIDE.md](./DATABASE_BACKUP_GUIDE.md).

Current evidence: 61 backend tests pass; the frontend production build and live local frontend/backend health checks pass. PostgreSQL restore, Docker/Redis/Celery runtime, live SMTP, TLS/DNS, browser testing and real 200-employee load testing remain to be completed in an authorized target environment. This repository does not claim that production deployment is verified.

Phase 1 provides the production-oriented foundation for WorkPulse:

- React + Vite + Tailwind CSS frontend
- Flask REST API
- JWT authentication
- PostgreSQL production database support
- SQLite local development fallback
- Redis and Celery configuration
- Flask-SocketIO configuration
- Docker and Docker Compose deployment
- Flask-Migrate database migrations
- Professional login and role-aware application layouts
- Database-backed health endpoint

## Prerequisites

- Python 3.14 (the version used by the backend container) and `py`
- Node.js 22 and npm
- PostgreSQL 17 for production; SQLite is sufficient for local development and tests
- Redis 7 for Celery schedules and Redis-backed Socket.IO
- Docker Engine with Docker Compose v2 for the container deployment

## Local development

### 1. Frontend

```powershell
cd frontend
npm.cmd install
npm.cmd run dev -- --host 127.0.0.1
```

Frontend: http://127.0.0.1:5173

The shared Axios client uses `VITE_API_URL` (defaults to `/api`). During Vite development, `/api` and `/socket.io` proxy to `VITE_API_PROXY_TARGET` (defaults to `http://127.0.0.1:5000`). Copy `frontend/.env.example` to `.env` to override either value. For direct cross-origin API access, set `VITE_API_URL` to the backend API base and configure the backend `CORS_ORIGINS` with the exact frontend origin.

### 2. Backend

```powershell
cd backend
py -m pip install -r requirements.txt
Copy-Item .env.example .env
$env:BOOTSTRAP_ADMIN_EMAIL = "admin@your-company.example"
$env:BOOTSTRAP_ADMIN_PASSWORD = (py -c "import secrets; print(secrets.token_urlsafe(24))")
Write-Host "One-time administrator password: $env:BOOTSTRAP_ADMIN_PASSWORD"
py init_db.py
Remove-Item Env:\BOOTSTRAP_ADMIN_EMAIL
Remove-Item Env:\BOOTSTRAP_ADMIN_PASSWORD
py -m flask --app app db upgrade
py app.py
```

API: http://127.0.0.1:5000

Health check:

```powershell
curl.exe http://127.0.0.1:5000/api/health
```

On a new local database, configure one-time administrator credentials before starting the backend. Use a unique email address and a randomly generated password of at least 16 characters; the application does not create an administrator with a default password. Remove `BOOTSTRAP_ADMIN_EMAIL` and `BOOTSTRAP_ADMIN_PASSWORD` from the process environment after the account is created.

## PostgreSQL, Redis and Docker

Docker is not available in the current Windows environment, so containers could not be launched locally. The Compose stack keeps PostgreSQL, Redis, and the backend on a private network; only the frontend proxy is published, bound to loopback by default. Put it behind a TLS-terminating reverse proxy or managed ingress before external access.

Copy `.env.production.example` to `.env.production`, fill in unique secrets and service settings, and use a `DATABASE_URL` whose hostname is `postgres` for this Compose network. Do not commit the environment file. Set `APP_DOMAIN` to the public hostname and configure SMTP for verification and password-reset mail. For the first startup only, provide a unique administrator email and a random bootstrap password of at least 16 characters; remove both bootstrap values from the environment after creation.

Start the stack on a machine with Docker and TLS ingress configured:

```powershell
docker compose --env-file .env.production run --rm backend flask --app app db upgrade
docker compose --env-file .env.production up --build -d
```

For production backup, migration review, TLS ingress, and smoke-test steps, follow the [deployment guide](./docs/DEPLOYMENT_GUIDE.md).

Services:

- Frontend proxy: `127.0.0.1:8080` by default (not a public TLS endpoint)
- Backend, PostgreSQL, and Redis: private Compose network only

Generate distinct secrets rather than copying example values. The `DATABASE_URL` password must be URL-encoded and match `POSTGRES_PASSWORD`. For cloud ingress on a separate private host, bind the frontend port only to a private interface by setting `FRONTEND_BIND_ADDRESS`; firewall all direct HTTP access and configure TLS redirect plus HSTS at the trusted TLS ingress.

## Migrations

```powershell
cd backend
py -m flask --app app db upgrade
```

## Phase 2 authentication

Phase 2 adds:

- Employee registration with automatic `WP-XXXXXX` employee IDs
- bcrypt password hashing with compatibility for existing Werkzeug password hashes
- Pending, Approved, and Rejected registration states
- Email verification and password reset tokens
- Resend verification instructions for unverified accounts (requires configured SMTP)
- Access and refresh JWTs
- Revoked-token logout
- Administrator-only approval and account management APIs
- Employee profile management
- Login and account action audit logs
- Protected login, registration, forgot-password, reset-password, and verification pages

Authentication endpoints:

- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/refresh`
- `POST /api/auth/logout`
- `POST /api/auth/verify-email`
- `POST /api/auth/resend-verification`
- `POST /api/auth/forgot-password`
- `POST /api/auth/reset-password`
- `GET /api/auth/me`
- `PATCH /api/auth/profile`
- `GET /api/admin/pending-employees`
- `POST /api/admin/employees/<id>/approve`
- `POST /api/admin/employees/<id>/reject`
- `POST /api/admin/employees/<id>/activation`
- `GET /api/admin/login-activity`

## Phase 3 dashboards and analytics

Phase 3 adds role-protected admin and employee dashboards, database-backed workforce summaries and charts, responsive sidebar routes, employee attendance actions, profile settings, and paginated employee search. Dashboard totals and analytics are queried from saved PostgreSQL/SQLite records; empty states are shown when a data set has no records.

Dashboard endpoints:

- `GET /api/dashboard/admin` — administrator-only KPIs and chart series
- `GET /api/dashboard/employee` — signed-in employee's own attendance, tasks, leave balances, interviews, reports, and notifications
- `GET /api/dashboard/attendance-summary`
- `GET /api/dashboard/task-summary`
- `GET /api/dashboard/leave-summary`
- `GET /api/dashboard/interview-summary`
- `GET /api/dashboard/department-summary`

The frontend defaults to the same-origin `/api` path. Vite proxies it to `http://127.0.0.1:5000` in development, and the production Nginx configuration proxies it to the backend container. Set `VITE_API_URL` only when deploying the frontend with a separately hosted API.

### Run locally

In PowerShell, start the backend:

```powershell
cd backend
py -m pip install -r requirements.txt
$env:DATABASE_URL = "sqlite:///workpulse.db"
py app.py
```

In a second PowerShell terminal, start the frontend:

```powershell
cd frontend
npm.cmd install
npm.cmd run dev
```

Use the URL printed by Vite (normally `http://localhost:5173`). Registration and recovery email delivery require SMTP configuration. Reset and verification tokens are never returned by the API; links are delivered to verified/registered email addresses when SMTP is configured.

Run the backend tests and frontend checks:

```powershell
cd backend
py -m unittest discover -s tests -v
```

```powershell
cd frontend
npm.cmd run lint
npm.cmd run build
```

## Phase 11 performance management and employee evaluation

Phase 11 adds KPI definitions and employee KPI assignments, measurable targets with append-only progress evidence, review cycles, employee self-assessments, manager evaluations, transparent scorecards, optional performance support plans, appraisal recommendations, notifications, and audit history. Super Admin provides organization-wide HR oversight; managers are existing employee accounts and can access only direct reports. Employees can access only their own targets, reviews, evidence, and support plans. Compensation amounts are visible only to Super Admin.

Objective target scores use `min(actual / target × 100, 100)`. Qualitative criteria are rated by a manager on a 0–100 scale and require reviewer comments and a rationale. Quantitative score adjustments require actual evidence and a reason. The overall weighted score is `sum(score × weightage) / sum(weightage)` and is shown only when every scorecard criterion has a score; otherwise the review is explicitly marked `Insufficient Data` and no overall score is stored. Overlapping active target weights cannot exceed 100%. Attendance, GPS/location history, and unverified productivity assumptions are not inputs to performance scores.

Performance endpoints (JWT required throughout):

- `GET /api/performance/kpis`, `POST /api/performance/kpis`, `PUT /api/performance/kpis/<id>`
- `POST /api/performance/kpis/<id>/assignments` — assign a KPI and target to selected employees
- `GET /api/performance/targets/my`, `GET /api/performance/targets`, `POST /api/performance/targets`
- `POST /api/performance/targets/<id>/progress` — submit a progress snapshot with optional private evidence
- `GET /api/performance/cycles`, `POST /api/performance/cycles`, `POST /api/performance/cycles/<id>/assignments`
- `GET /api/performance/reviews/my`, `GET /api/performance/reviews`, `GET /api/performance/reviews/<id>`
- `POST /api/performance/reviews/<id>/self-assessment` — multipart evidence uploads supported
- `POST /api/performance/reviews/<id>/manager-evaluation`, `/request-changes`, `/complete`
- `POST /api/performance/reviews/<id>/pip`, `POST /api/performance/pips/<id>/acknowledge`
- `GET /api/performance/pips/my`, `GET /api/performance/pips`
- `POST /api/performance/pips/<id>/goals/<goal_id>/progress`, `POST /api/performance/pips/<id>/complete`
- `POST /api/performance/reviews/<id>/appraisal`, `GET /api/performance/appraisals`, `POST /api/performance/appraisals/<id>/decision`
- `GET /api/performance/analytics`, `GET /api/performance/audit/<entity_type>/<id>`
- `GET /api/performance/evidence/<id>/download` — private authorized delivery

The additive Phase 11 migration creates new performance tables without dropping or rewriting existing workforce records:

```powershell
cd backend
$env:DATABASE_URL = "sqlite:///workpulse.db"
py -m flask --app app db upgrade
```

Set `PRIVATE_PERFORMANCE_FILES_DIR` to a protected persistent directory when using local storage. Evidence files are signature-checked PDF/DOC/DOCX/JPG/PNG uploads, limited to 5 MB each and five files per submission. Docker Compose persists them in `performance_files_data`. The frontend adds `/admin/performance`, `/employee/performance`, and `/employee/team-performance`. Super Admin finalization is required after manager evaluation; support-plan acknowledgment records receipt, not agreement.

Run backend and frontend from their respective directories as shown in the Phase 7 local-development section. Verify Phase 11 and existing functionality with:

```powershell
cd backend
py -m unittest discover -s tests -v
```

```powershell
cd frontend
npm.cmd run lint
npm.cmd run build
```

The local run command explicitly selects SQLite so it works without a local database service. For PostgreSQL, configure `DATABASE_URL` using the connection string in `.env.example` and apply migrations with `py -m flask --app app db upgrade`.

## Phase 4 employee management

Phase 4 adds a paginated, searchable employee directory; employee detail and profile tabs; admin employee creation and editing; employee self-service for permitted personal fields; department and designation management; employment status history; and private document/profile-photo storage. Employee records with related history are deactivated or transitioned rather than deleted. Documents and profile photos are limited to PDF/JPG/PNG uploads (5 MB maximum) and are available only through authenticated API downloads.

Employee management endpoints (all require an authenticated, approved account; admin operations require the Super Admin role):

- `GET /api/employees` — search, department/designation/status filters, sorting, and pagination
- `POST /api/employees` — create an employee
- `GET /api/employees/<id>` — employee profile and history
- `PUT /api/employees/<id>` — edit employee details (employees may edit permitted personal information only)
- `PATCH /api/employees/<id>/status` — transition employment status
- `GET /api/employees/<id>/documents`
- `POST /api/employees/<id>/documents`
- `GET /api/employees/<id>/documents/<document_id>/download`
- `GET /api/employees/<id>/photo` — authenticated profile-photo delivery
- `GET /api/departments`, `POST /api/departments`, `PUT /api/departments/<id>`
- `GET /api/departments/<id>/employees` — paginated department employees
- `GET /api/designations`, `POST /api/designations`, `PUT /api/designations/<id>`

The Phase 4 migration is additive and preserves existing employee records:

```powershell
cd backend
py -m flask --app app db upgrade
```

For a local SQLite run, start the backend from `backend` after applying the migration:

```powershell
$env:DATABASE_URL = "sqlite:///workpulse.db"
py -m flask --app app db upgrade
py app.py
```

Start the frontend in a second terminal:

```powershell
cd frontend
npm.cmd run dev
```

Phase 4 backend tests run with `py -m unittest discover -s tests -v` from `backend`. Frontend checks run with `npm.cmd run lint` and `npm.cmd run build` from `frontend`.

## Phase 5 smart attendance and location

Phase 5 extends the existing attendance records and adds break history, configurable attendance policies, office geofences, correction requests, and audited location events. Server-side UTC timestamps are converted using the policy's IANA timezone for business dates and late/early calculations. Existing attendance history is preserved by additive migrations.

Employee attendance features include check-in/out, break start/end, personal monthly history, correction requests, and a visible location-sharing control. The browser requests GPS permission only after a user initiates an attendance action or explicitly starts location sharing. Sharing can be paused or stopped, pauses when the page is hidden, and live updates are limited to one every 30 seconds. Denied or unavailable GPS is recorded; it only blocks attendance when the administrator has enabled and required geofencing. No hidden or background location tracking is used.

Admin attendance features include date-filtered employee lists, daily summary and calendar, correction review, attendance policy and office management, location verification history, and actual database-backed XLSX/PDF exports. Employees can only view or request corrections for their own attendance; admin operations require the Super Admin role.

Attendance endpoints:

- `POST /api/attendance/check-in`, `POST /api/attendance/check-out`
- `POST /api/attendance/break-start`, `POST /api/attendance/break-end`
- `GET /api/attendance/my-history?month=YYYY-MM`
- `GET /api/attendance/summary?date=YYYY-MM-DD` — admin summary
- `GET /api/attendance/admin?date=YYYY-MM-DD` — admin employee rows and filters
- `GET /api/attendance/calendar?month=YYYY-MM` — admin monthly calendar
- `POST /api/attendance/correction-request`
- `GET /api/attendance/correction-requests`, `PATCH /api/attendance/correction-requests/<id>` — admin review
- `GET /api/attendance/policies` — read policy; `PUT /api/attendance/policies` — admin updates it
- `GET /api/attendance/offices`, `POST /api/attendance/offices`, `PUT /api/attendance/offices/<id>` — admin office geofences
- `POST /api/attendance/location-sharing/start|pause|stop` and `POST /api/attendance/location` — explicit employee location sharing
- `GET /api/attendance/<id>/locations` — authorized location history
- `GET /api/attendance/admin/export?date=YYYY-MM-DD&format=xlsx|pdf&report_type=daily|monthly|employee|late|absent|working_hours`

### Run Phase 5 locally (PowerShell)

Backend terminal:

```powershell
cd backend
py -m pip install -r requirements.txt
$env:DATABASE_URL = "sqlite:///workpulse.db"
$env:WORKPULSE_TIMEZONE = "UTC"
py -m flask --app app db upgrade
py app.py
```

Frontend terminal:

```powershell
cd frontend
npm.cmd install
npm.cmd run dev -- --host 127.0.0.1
```

Run backend tests and frontend checks:

```powershell
cd backend
py -m unittest discover -s tests -v
```

```powershell
cd frontend
npm.cmd run lint
npm.cmd run build
```

Set `WORKPULSE_TIMEZONE` to the company's IANA timezone (for example `America/New_York`) before starting the backend. Set `DATABASE_URL` to the PostgreSQL URL from `.env.example` for PostgreSQL, then run `py -m flask --app app db upgrade`. Phase 5 was validated locally with SQLite; PostgreSQL and Docker execution require an available PostgreSQL/Docker environment and were not verified here.

## Phase 6 advanced task management

Phase 6 extends the existing task records with individual assignment workflows, audit history, review decisions, secure attachments, and task analytics. Employees see only their own active assignments. Super Admins can manage all tasks; employees who have direct reports can create, assign, and review tasks for those reports. A task's deadline/overdue indicator is calculated separately from its workflow status.

Task endpoints (all require an active, approved JWT account; manager operations require a Super Admin or authorized reporting manager):

- `GET /api/tasks?page=1&per_page=20&search=...&status=...&priority=...` — scoped, paginated task list
- `GET /api/tasks/assignable-employees` — paginated employees available to the current manager
- `POST /api/tasks`, `GET /api/tasks/<id>`, `PUT /api/tasks/<id>` — create, inspect, and update tasks
- `POST /api/tasks/<id>/assign` — assign or reassign one or more employees
- `POST /api/tasks/<id>/start`, `/update-progress`, `/pending`, `/comments`, `/submit` — employee workflow
- `POST /api/tasks/<id>/review` — manager approval or change request
- `POST /api/tasks/<id>/cancel` — cancel a task without deleting history
- `POST /api/tasks/<id>/attachments`, `GET /api/tasks/<id>/attachments/<attachment_id>/download` — validated private uploads/downloads
- `GET /api/tasks/analytics` — real database-backed task counts, employee completion, department distribution, completion time, and on-time rate

Attachments are restricted to PDF/JPG/PNG, checked against file signatures, capped at 5 MB each and five files per upload, and delivered only through an authenticated, authorized download endpoint. The Docker backend stores task files in the persistent `task_files_data` volume. Configure a persistent private storage location when deploying outside Docker.

Apply the additive Phase 6 migration from the backend directory:

```powershell
cd backend
$env:DATABASE_URL = "sqlite:///workpulse.db"
py -m flask --app app db upgrade
```

Run the backend and frontend locally in separate PowerShell terminals:

```powershell
cd backend
$env:DATABASE_URL = "sqlite:///workpulse.db"
$env:WORKPULSE_TIMEZONE = "UTC"
py -m flask --app app db upgrade
py app.py
```

```powershell
cd frontend
npm.cmd install
npm.cmd run dev -- --host 127.0.0.1
```

Run backend tests, frontend lint, and the production frontend build:

```powershell
cd backend
py -m unittest discover -s tests -v
```

```powershell
cd frontend
npm.cmd run lint
npm.cmd run build
```

Automatic due-date reminders require Redis plus a Celery worker and Beat scheduler. Start the Docker stack with `docker compose up --build`; the Compose configuration starts both Celery services. For local services, start Redis, then run these commands from `backend` in separate terminals:

```powershell
py -m celery -A celery_app.celery worker --loglevel=info
```

```powershell
py -m celery -A celery_app.celery beat --loglevel=info
```

## Phase 7 leave management

Phase 7 retains the existing legacy `leave_balances` table and leave request history while adding configurable leave types and policies, annual per-type balance accounts, immutable balance transactions, review history, and private supporting documents. Default types are Casual Leave (CL), Sick Leave (SL), Earned Leave (EL), Unpaid Leave (LWP), and disabled Optional Leave (OL). Super Admins can update allocations and rules; managers can only review direct reports. Employee balance views are self-scoped.

Working-day calculations exclude configured weekly holidays and dates in `company_holidays`. Pending and changes-requested leave reserve availability but do not deduct it. Paid balances are deducted only in the same database transaction that approves a request; unpaid leave does not change paid balances. Requests cannot span calendar years. Half-day leave is available only when enabled and only on a working day. Existing employee documents remain private; leave documents are PDF/JPG/PNG, signature-checked, and limited to 5 MB each.

Leave endpoints (JWT required throughout):

- `GET /api/leaves/capabilities` — returns whether the logged-in employee can review direct reports' requests
- `POST /api/leaves` — apply with `leave_type_id`, date range, reason, optional `half_day` and multipart `documents`
- `GET /api/leaves/my?page=1&per_page=20&status=...`, `GET /api/leaves/my-balance?year=YYYY`
- `GET /api/leaves/<id>`, `POST /api/leaves/<id>/cancel`, `POST /api/leaves/<id>/resubmit` after changes are requested
- `GET /api/leaves/admin`, `GET /api/leaves/pending` — Super Admin organization scope or manager direct-report scope
- `POST /api/leaves/<id>/approve`, `/reject`, `/request-changes`
- `GET /api/leaves/calendar?year=YYYY&month=M`, `GET /api/leaves/analytics`
- `GET /api/leaves/admin/export?format=xlsx|pdf`
- `GET /api/leaves/<id>/documents/<document_id>/download` — private authorized delivery
- `GET /api/leave-types`, `POST /api/leave-types`, `PUT /api/leave-types/<id>`
- `GET /api/leave-policies`, `PUT /api/leave-policies/1`
- `GET /api/leave-holidays`, `POST /api/leave-holidays`, `PUT|DELETE /api/leave-holidays/<id>`

The Phase 7 migrations are additive and preserve existing leave records. They seed any missing standard leave types and the default calendar policy, map recognized legacy leave types, and backfill paid balance deductions for approved historical requests without duplicating existing transactions. Run them from `backend`:

```powershell
$env:DATABASE_URL = "sqlite:///workpulse.db"
py -m flask --app app db upgrade
```

Run the backend and frontend in separate PowerShell terminals:

```powershell
cd backend
py -m pip install -r requirements.txt
$env:DATABASE_URL = "sqlite:///workpulse.db"
$env:WORKPULSE_TIMEZONE = "UTC"
py -m flask --app app db upgrade
py app.py
```

```powershell
cd frontend
npm.cmd install
npm.cmd run dev -- --host 127.0.0.1
```

Phase 7 backend tests and frontend checks:

```powershell
cd backend
py -m unittest discover -s tests -v
```

```powershell
cd frontend
npm.cmd run lint
npm.cmd run build
```

## Phase 8 daily reports and field activities

Phase 8 adds employee-owned daily reports with draft, submission, review, change-request, and rejection workflows; validated private report attachments; reporting-manager scoped reviews; missing-report and work-summary analytics; and organization-wide Super Admin access. Each employee may maintain one non-rejected report per work date. Reports use submitted work metrics and do not infer productivity or performance.

Field activities support multi-employee assignments, scoped manager assignment and review, progress updates, delay reasons, cancellation/reassignment audit history, private proof uploads, and map display for destinations with explicitly supplied coordinates. GPS is opt-in and limited to an in-progress activity: the employee starts sharing, sees its status, and can pause or stop it. Location is only submitted by the visible foreground page; GPS denial or unavailability does not block reports or activity completion. Addresses are not automatically geocoded.

Daily report endpoints (JWT required; review access is Super Admin or the employee's reporting manager):

- `POST /api/daily-reports` — create a draft or submitted report, optionally with multipart attachments
- `GET /api/daily-reports/my?page=1&per_page=20&status=...`
- `GET /api/daily-reports/<id>`, `PUT /api/daily-reports/<id>`, `POST /api/daily-reports/<id>/submit`
- `GET /api/daily-reports/admin?page=1&per_page=20&search=...&status=...&date=...&department=...`
- `POST /api/daily-reports/<id>/approve`, `/request-changes`, `/reject`
- `GET /api/daily-reports/analytics?date=YYYY-MM-DD&from=YYYY-MM-DD&to=YYYY-MM-DD`
- `GET /api/daily-reports/capabilities`
- `GET /api/daily-reports/<id>/attachments/<attachment_id>/download` — private authorized delivery

Field activity endpoints:

- `POST /api/field-activities`, `GET /api/field-activities`, `GET /api/field-activities/my`
- `GET /api/field-activities/<id>`, `PUT /api/field-activities/<id>` — inspect or update assignment details
- `POST /api/field-activities/<id>/accept`, `/start`, `/update`, `/check-in`, `/check-out`, `/submit`
- `POST /api/field-activities/<id>/review`, `/cancel`
- Consent-based location sharing is handled by the Phase 9 `/api/location/share/*` and `/api/location/update` endpoints below. The legacy field-activity location endpoints do not start collection.
- `GET /api/field-activities/map`, `GET /api/field-activities/analytics`
- `GET /api/field-activities/<id>/assignments/<assignment_id>/attachments/<attachment_id>/download`

Apply the additive Phase 8 migration from `backend`; existing report and activity rows are preserved, and legacy activities are represented as assignments:

```powershell
cd backend
$env:DATABASE_URL = "sqlite:///workpulse.db"
py -m flask --app app db upgrade
```

Start the backend and frontend using the Phase 7 local-development commands above. Verification commands (run from their respective directories):

```powershell
cd backend
py -m unittest discover -s tests -v
```

```powershell
cd frontend
npm.cmd run lint
npm.cmd run build
```

## Phase 9 consent-based live location

Phase 9 adds explicit, activity-scoped location consent; employee-controlled foreground sharing; live Leaflet maps for authorized Super Admins and reporting managers; JWT-authenticated Socket.IO rooms with polling fallback; rate-limited and validated GPS updates; audited location history; configurable retention; and optional geofencing. Location is not collected in the background. GPS denial or unavailability does not block unrelated work. Paused and stopped employees are removed from the live map, and location details are not broadcast in pause/stop events.

Location sharing endpoints (JWT required):

- `GET /api/location/capabilities`
- `POST /api/location/share/start` — requires explicit consent, the current notice version, and an in-progress assigned activity
- `POST /api/location/share/pause`, `/resume`, `/stop`
- `GET /api/location/share/status`, `GET /api/location/current`
- `POST /api/location/update` — server validates ownership, consent, coordinates, timestamp, accuracy, duplicate updates, and minimum interval

Authorized manager/Super Admin endpoints:

- `GET /api/location/live`
- `GET /api/location/employee/<id>`, `GET /api/location/activity/<id>`
- `GET /api/location/history?page=1&per_page=20&employee_id=...&activity_id=...`
- `GET /api/location/analytics`
- `GET /api/location/geofence/<activity_id>`, `PUT /api/location/geofence/<activity_id>`
- `GET /api/location/settings`, `PUT /api/location/settings` — Super Admin only

Socket.IO uses the `/location` namespace. The server emits `location:share_started`, `location:update`, `location:share_paused`, `location:share_resumed`, `location:share_stopped`, `location:share_expired`, and `location:employee_status_changed` only to authorized user/manager/admin rooms. Connected clients revalidate JWT status periodically. Redis is configured as the message queue in Docker Compose; local development can leave `SOCKETIO_MESSAGE_QUEUE` unset to use a single-process server. The dashboard polls the authorized REST API as a fallback if Socket.IO is disconnected.

The Phase 9 migration is additive. It creates location consent/session/access-audit/retention tables, adds geofence and retention metadata, and assigns a default retention expiry to existing field-activity location rows. It does not delete existing data:

```powershell
cd backend
$env:DATABASE_URL = "sqlite:///workpulse.db"
py -m flask --app app db upgrade
```

Run the backend and frontend with the commands in the Phase 7 section. For automatic one-minute session-expiry and retained-location cleanup in local development, also run the existing Celery worker and beat processes with Redis available:

```powershell
cd backend
py -m celery -A celery_app.celery worker --loglevel=info
```

```powershell
cd backend
py -m celery -A celery_app.celery beat --loglevel=info
```

The Docker Compose stack includes PostgreSQL, Redis, the Socket.IO-enabled backend, Celery worker, and Celery beat:

```powershell
docker compose up --build
```

Validate the project from the respective directories:

```powershell
cd backend
py -m unittest discover -s tests -v
```

```powershell
cd frontend
npm.cmd run lint
npm.cmd run build
```

Browser GPS is foreground-only and may stop when a tab is hidden, the browser is suspended, or the browser is closed. Location history is visible only to authorized managers/Super Admins and is automatically deleted by the scheduled cleanup after the configured retention period. Redis-backed multi-worker delivery and real hardware GPS were not exercised in the local test environment.

## Phase 10 recruitment and interview management

Phase 10 adds job openings, candidate profiles and private documents, recruiter assignments, application-stage history, internal notes, interview panels and scheduling, confidential interviewer feedback, hiring decisions, pending employee onboarding, recruitment analytics, and configurable candidate record retention. Super Admins have organization-wide access. Employee accounts can access only job openings and candidates assigned to them, or interviews on which they are panelists. Candidate files are stored privately and served through authorized downloads; selected candidates become inactive, unapproved employee records for the existing administrator approval workflow.

Recruitment endpoints (all require an active, approved JWT account):

- `GET /api/jobs?page=1&per_page=20&status=Open&search=...`, `POST /api/jobs`
- `GET /api/jobs/<id>`, `PUT /api/jobs/<id>`, `PATCH /api/jobs/<id>/status`
- `GET /api/candidates?page=1&per_page=20&search=...&job_id=...&status=...`
- `POST /api/candidates` — creates a candidate and application for an open job
- `GET /api/candidates/<id>`, `PUT /api/candidates/<id>`, `GET /api/candidates/<id>/history`
- `POST /api/candidates/<id>/stage`, `POST /api/candidates/<id>/notes`
- `POST /api/candidates/<id>/documents`, `GET /api/candidates/<id>/documents/<document_id>/download`
- `POST /api/candidates/<id>/decision`, `/archive`, `/convert-to-employee`
- `GET /api/recruitment/pipeline`, `GET /api/recruitment/analytics`
- `POST /api/interviews`, `GET /api/interviews?page=1&per_page=20`, `GET /api/interviews/calendar`
- `GET /api/interviews/<id>`, `PUT /api/interviews/<id>`, `POST /api/interviews/<id>/reschedule`, `/cancel`, `/feedback`
- `GET /api/recruitment/policy`, `PUT /api/recruitment/policy` — Super Admin retention settings

Interview scheduling requires timezone-aware ISO datetimes, an assigned candidate application, and at least one active interviewer. Overlapping panel bookings return HTTP 409; only Super Admins can explicitly override a conflict. Interviewers can see and edit their own feedback; assigned recruiters and Super Admins can review panel feedback. Candidate documents are signature-checked PDF/DOC/DOCX/JPG/PNG files, limited to 5 MB each and five per upload.

Apply the additive Phase 10 migration from `backend`; existing interview records are retained:

```powershell
cd backend
$env:DATABASE_URL = "sqlite:///workpulse.db"
py -m flask --app app db upgrade
```

Run the backend and frontend using the Phase 7 commands above. Candidate-retention archival runs daily through the existing Celery Beat scheduler and therefore requires Redis plus the worker and Beat processes. Docker Compose stores candidate documents in the persistent `candidate_files_data` volume. For local storage, set `PRIVATE_CANDIDATE_FILES_DIR` to a protected persistent directory.

## Phase 12 operations

Phase 12 adds secret-safe administrator bootstrapping, SMTP-delivered verification/reset links, production configuration validation, private Compose networking and persistent uploads, and a schema-alignment migration. It does not add another workforce module.

For local development, the commands above use SQLite and an ephemeral development JWT key unless you set one yourself. For Docker Compose, copy `.env.production.example` to `.env.production`, configure its values privately, and use the explicit migration command in [docs/DEPLOYMENT_GUIDE.md](./docs/DEPLOYMENT_GUIDE.md). Do not publish the backend, PostgreSQL, or Redis ports. TLS must terminate at a trusted HTTPS ingress before external access.

The Phase 12 migration is `a12b34c56d78`. It adds missing indexes and tightens required columns only when existing rows satisfy the constraints; it stops with an explicit error if null or duplicate values would make the migration unsafe. It does not delete or rewrite application records.

The available Windows environment did not have Docker, PostgreSQL client tools, or Redis CLI, so Docker image builds, PostgreSQL migrations, Redis multi-worker delivery, and cloud deployment remain unverified. See the [testing report](./docs/TESTING_REPORT.md) for measured results and limits.

Verify the recruitment workflows and application:

```powershell
cd backend
py -m unittest discover -s tests -v
```

```powershell
cd frontend
npm.cmd run lint
npm.cmd run build
```
