# Self-Hosting

TokenPanel is designed to run as a Docker-based self-hosted service with MongoDB, a production API container, optional Caddy HTTPS, backups, migrations, and rollback-aware updates.

## Production layout

Default paths:

- App checkout: `/opt/tokenpanel`
- Operator config: `/etc/tokenpanel/tokenpanel.yml`
- Generated deploy config: `/etc/tokenpanel/generated/`
- Config snapshots (update/rollback): `/etc/tokenpanel/snapshots/`
- Shared data: `/var/tokenpanel/shared`
- Manager CLI: `tokenpanel`

Important manager files:

- `/opt/tokenpanel/manager/bin/tokenpanel`
- `/opt/tokenpanel/manager/bin/tokenpanel-setup`
- `/opt/tokenpanel/manager/lib/*.sh`
- `/opt/tokenpanel/manager/templates/*.tmpl`
- `/opt/tokenpanel/manager/release/` (generated release manifest fragments)

## Operator commands

```bash
tokenpanel status
tokenpanel start
tokenpanel stop
tokenpanel restart
tokenpanel update
tokenpanel config status|render|check|migrate [image-tag]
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

- `update` runs a safe update: preflight, backup, build, **config render from target image**, pre-migrations, health-check-gated swap, post-migrations, rollback on failure.
- `config render` regenerates `/etc/tokenpanel/generated/` from `tokenpanel.yml` and the target release.
- `config check` validates operator config against the release field registry.
- `config migrate` migrates legacy `/etc/tokenpanel/.env` to `tokenpanel.yml` when needed.
- `backup` uses `mongodump` and checks free disk before writing.
- `restore` restores from a selected backup.
- `reset` wipes data and requires strong confirmation.
- `destroy` removes containers but keeps data.

## Config

### Operator file

Edit only:

```bash
/etc/tokenpanel/tokenpanel.yml
```

Example:

```yaml
domain: panel.example.com
adminEmail: admin@example.com
timezone: UTC

proxy:
  mode: caddy
  trustProxy: true
  trustCloudflare: false

database:
  user: tokenpanel
  password: change-me
  name: tokenpanel

api:
  jwtSecret: change-me-to-a-long-random-secret
```

Apply:

```bash
tokenpanel config render
tokenpanel restart
```

### Generated files

```bash
/etc/tokenpanel/generated/
```

Do not edit generated compose, env, Caddyfile, or release metadata by hand. They are rendered from the operator YAML and the release field registry (`@tokenpanel/config` / `manager/release/`).

### Secrets

Do not rotate `JWT_SECRET` / `api.jwtSecret` casually. It signs admin JWTs and derives the key used for encrypted provider API keys at rest.

Required runtime material still includes a strong JWT secret and a MongoDB URI (generated from `database.*` unless overridden).

## Data

MongoDB data, backups, and certificate material live under `/var/tokenpanel/shared`.

Backups should be treated as sensitive because they include customers, usage records, encrypted provider credentials, and API key hashes.

## Migrations

TokenPanel uses ordered migrations in:

- `packages/db/migrations/pre`
- `packages/db/migrations/post`

Discourse-style deploy flow (`tokenpanel update`):

1. **pre/** from the new image (old container still serving) — additive only
2. **swap** to the new container
3. **post/** from the live new container — destructive allowed

API boot runs **pre only** so a restart never re-runs destructive post work.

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
bun run db:migrate -- --phase=pre
# or
bun run db:migrate -- --phase=post
```

Operator:

```bash
tokenpanel migrate pre
tokenpanel migrate post
```

Migration files under `packages/db/migrations/{pre,post}/` are **immutable** after apply (checksummed). Fix-ups need a new migration, not edits to applied files.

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

If admin and API are split across origins, set allowed origins in operator config (`api.corsOrigins` / `CORS_ORIGINS` in generated env):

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
4. Ensure operator config / migrate legacy `.env` if needed.
5. Snapshot current config.
6. Render config from the **target** image/release.
7. Pre-deploy migrations.
8. Health-check-gated container swap.
9. Post-deploy migrations.
10. Rollback (container + config snapshot) if health checks fail before cutover completes.

Run:

```bash
tokenpanel update
```

Upgrade compatibility rule: pre-swap work must not depend on endpoints, env keys, or helpers that exist only on the target release. Prefer probing the running image with legacy-safe checks.

## Health check

```bash
curl https://your-domain.example/health
```

Expected when MongoDB is reachable:

```json
{
  "status": "ok"
}
```

If MongoDB is unreachable:

```http
503
```

```json
{
  "status": "unavailable"
}
```

Manager health waits on container status during start/update/swap.

## Security checklist

- Use HTTPS for all public and admin traffic.
- Use a strong `api.jwtSecret` / `JWT_SECRET` (32+ random chars).
- Use strong MongoDB credentials.
- Keep backups private and encrypted.
- Limit server SSH access.
- Issue customer API keys per customer, not shared globally.
- Revoke customer keys when compromised.
- Use model whitelists for customer keys that should not access every model.
- Scope management API keys to the minimum scopes needed.
- Use customer suspension for temporary blocking.
- Use customer closure only when the customer should no longer be billed or active.
