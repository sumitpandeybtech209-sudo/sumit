# WorkPulse Deployment Guide

Deployment is not approved until the target provider, domain and maintenance plan are confirmed.

The proposed public domain is `sumitinvovate.info`. DNS currently does not resolve, so configure an A/AAAA record only after the target VPS public IP is confirmed.

## Prepare

1. Provision PostgreSQL, Redis and a host with Docker Compose.
2. Copy `.env.production.example` to a private `.env.production` and fill unique secrets.
3. Restrict the environment file to the deployment operator.
4. Configure DNS and a trusted TLS reverse proxy.
5. Create a verified PostgreSQL backup before migration.

## Build and migrate

```bash
docker compose --env-file .env.production build
docker compose --env-file .env.production run --rm backend flask --app app db heads
docker compose --env-file .env.production run --rm backend flask --app app db upgrade
docker compose --env-file .env.production run --rm backend flask --app app db check
docker compose --env-file .env.production up -d
```

## Verify

- HTTPS redirects to HTTPS.
- `/api/health/live` and `/api/health/ready` respond.
- Login, role routing and one workflow work.
- Private document URLs require authorization.
- PostgreSQL and Redis survive a container restart.
- Logs contain request IDs but no passwords or secrets.

Do not remove bootstrap credentials until the initial administrator is confirmed.
