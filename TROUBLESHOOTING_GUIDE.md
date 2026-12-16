# WorkPulse Troubleshooting Guide

## Backend will not start

- Confirm `JWT_SECRET_KEY` is at least 32 characters and not a known placeholder.
- Production requires PostgreSQL and configured Redis/Socket.IO queue URLs.
- Run migrations and `db check`.
- Check safe JSON application logs for the request ID.

## Existing SQLite database reports missing columns

Back up the database, do not edit it manually, and run:

```powershell
py -m flask --app app db upgrade
py -m flask --app app db check
```

The migration chain is safe for isolated testing but a live migration requires explicit approval and a backup.

## Login or reset is blocked

- Registration requests require approval.
- Forgot-password requires verified email and SMTP.
- Too many auth requests return HTTP 429 and `Retry-After`.
- Confirm clock synchronization and JWT expiration settings.

## Frontend build or lint

Use `npm.cmd ci`, then `npm.cmd run build`. Review lint warnings without treating them as runtime failures.

## Backup failure

Review the backup record and safe error code in System Monitoring. Verify database connectivity, pg_dump availability, backup directory permissions and disk capacity.
