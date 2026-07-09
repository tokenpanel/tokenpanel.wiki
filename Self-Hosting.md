# Self-Hosting

TokenPanel is designed to run as a Docker-based self-hosted service with MongoDB, a production API container, optional Caddy HTTPS, backups, migrations, and rollback-aware updates.

## Production layout

Default paths:

- App checkout: `/opt/tokenpanel`
- Config: `/etc/tokenpanel`
- Shared data: `/var/tokenpanel/shared`
- Manager CLI: `tokenpanel`

Important manager files:

- `/opt/tokenpanel/manager/bin/tokenpanel`
- `/opt/tokenpanel/manager/bin/tokenpanel-setup`
- `/opt/tokenpanel/manager/lib/*.sh`
- `/opt/tokenpanel/manager/templates/*.tmpl`

## Operator commands

```bash
tokenpanel status
tokenpanel start
tokenpanel stop
tokenpanel restart
tokenpanel update
tokenpanel backup
tokenpanel restore <backup-file>
tokenpanel migrate
tokenpanel logs -f
tokenpanel enter api
tokenpanel doctor
tokenpanel rebuild
tokenpanel destroy
tokenpanel reset
tokenpanel version
```

Command notes:

- `update` runs a safe update flow with preflight checks, backup, build, migrations, health checks, swap, and rollback.
- `backup` uses `mongodump` and checks free disk before writing.
- `restore` restores from a selected backup.
- `reset` wipes data and requires strong confirmation.
- `destroy` removes containers but keeps data.

## Config

Production config lives under `/etc/tokenpanel`.

Common values:

- Domain and HTTPS mode.
- MongoDB username/password/database.
- `JWT_SECRET`.
- App port and reverse proxy settings.

Do not rotate `JWT_SECRET` casually. It signs admin JWTs and derives the key used for encrypted provider API keys.

## Data

MongoDB data, backups, and certificate material live under `/var/tokenpanel/shared`.

Backups should be treated as sensitive because they include customers, usage records, encrypted provider credentials, and API key hashes.

## Migrations

TokenPanel uses ordered migrations in:

- `packages/db/migrations/pre`
- `packages/db/migrations/post`

Pre-deploy migrations run on API boot and must be additive. Destructive operations are rejected by SafeMigrate in `pre`.

Post-deploy migrations are run by the manager update flow, not on every API boot.

Migration state is stored in MongoDB:

- `_migrations`
- `_migration_lock`

The lock has a TTL and heartbeat so abandoned migration holders expire.

Manual migration status from a checkout:

```bash
cd packages/db
bun run db:status
```

Run pending migrations:

```bash
cd packages/db
bun run db:migrate
```

## Production networking

Production can run in one-port mode:

- API routes under `/admin/*`, `/api/management/*`, and `/v1/*`.
- Admin SPA served by the API service.
- Optional Caddy reverse proxy terminates HTTPS.

Public customer integrations should use:

```text
https://your-domain.example/v1
```

Operator/admin automation should use:

```text
https://your-domain.example/admin
```

## CORS

If admin and API are on the same origin, no special CORS config is needed.

If admin and API are split across origins, set:

```text
CORS_ORIGINS=https://admin.example.com,https://other-admin.example.com
```

By default in development, the API reflects request origins. Production should restrict origins.

## Backup policy

Recommended:

- Run `tokenpanel backup` before updates.
- Store off-server backups for disaster recovery.
- Test restore periodically in a non-production environment.
- Encrypt backup storage.

TokenPanel uses transactions for billing settlement, but backups are still your recovery boundary for operator mistakes, disk failure, or bad deploys.

## Update flow

The manager update flow is designed to avoid silent partial deploys:

1. Preflight checks.
2. Backup.
3. Build on host.
4. Pre-deploy migrations.
5. Health-check-gated container swap.
6. Post-deploy migrations.
7. Rollback if health checks fail before cutover completes.

Run:

```bash
tokenpanel update
```

## Health check

```bash
curl https://your-domain.example/health
```

Expected:

```json
{
  "status": "ok"
}
```

## Security checklist

- Use HTTPS for all public and admin traffic.
- Use strong `JWT_SECRET`.
- Use strong MongoDB credentials.
- Keep backups private and encrypted.
- Limit server SSH access.
- Issue customer API keys per customer, not shared globally.
- Revoke customer keys when compromised.
- Use model whitelists for customer keys that should not access every model.
- Use customer suspension for temporary blocking.
- Use customer closure only when the customer should no longer be billed or active.
