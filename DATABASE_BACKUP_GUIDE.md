# WorkPulse Database Backup Guide

## Existing implementation

The application can create SQLite or PostgreSQL backup records, generate SQLite backups with integrity checking, run `pg_dump`/`pg_restore` inventory checks for PostgreSQL, calculate SHA-256 checksums and retain scheduled backup history.

Celery schedules database backup and cleanup in `celery_app.py`.

## Manual SQLite backup

Use an application-approved export or copy the live database only after stopping writers and creating a verified backup. Never delete or overwrite the live database during testing.

## PostgreSQL backup

Use a separate encrypted off-host backup location:

```bash
pg_dump -Fc -U "$POSTGRES_USER" -d "$POSTGRES_DB" -f workpulse.dump
pg_restore --list workpulse.dump > /dev/null
sha256sum workpulse.dump
```

## Restoration status

- Automated SQLite backup and integrity test: passed in repository tests.
- Separate restore test: passed for an SQLite copy.
- Live PostgreSQL backup/restore: not performed.
- Production restore approval: required before any live operation.

Do not restore over the live database until backup integrity, target isolation, row counts and application behavior are verified.
