# WorkPulse API Documentation

## Authentication

- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/refresh`
- `POST /api/auth/logout`
- `POST /api/auth/forgot-password`
- `POST /api/auth/reset-password`
- `POST /api/auth/verify-email`
- `POST /api/auth/resend-verification` (requires configured SMTP)
- `GET /api/auth/me`

## Core modules

- Dashboard: `/api/dashboard*`
- Employees: `/api/employees*`
- Departments/designations: `/api/departments*`, `/api/designations*`
- Attendance: `/api/attendance*`
- Tasks: `/api/tasks*`
- Leave: `/api/leaves*`, `/api/leave-types*`
- Reports: `/api/daily-reports*`, `/api/reports*`
- Field activities: `/api/field-activities*`
- Location: `/api/location*`
- Recruitment: `/api/jobs*`, `/api/candidates*`, `/api/interviews*`
- Performance: `/api/performance*`
- Analytics/audit: `/api/analytics*`, `/api/reports/export`, `/api/audit*`
- Notifications: `/api/notifications*`
- Monitoring: `/api/health*`, `/api/admin/system*`

## Authorization

Most routes require `Authorization: Bearer <access_token>`. Refresh tokens are accepted only by the refresh endpoint. Access is additionally scoped by role and reporting relationship.

## Health

- `/api/health`: database readiness
- `/api/health/live`: process liveness
- `/api/health/ready`: readiness

See `docs/API_DOCUMENTATION.md` for existing expanded route documentation.
