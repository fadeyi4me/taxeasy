# scripts/deploy/

Deployment scripts for staging and production environments.

Expected files:
- `migrate.sh` — Run Prisma migrations against production DB
- `health-check.sh` — Poll service health endpoints post-deploy
- `rollback.sh` — Revert the last migration if post-deploy checks fail
- `set-env.sh` — Inject secrets from a secure vault into the runtime environment

All deploy scripts must be idempotent (safe to run more than once).
Never commit credentials or production DATABASE_URLs here.
