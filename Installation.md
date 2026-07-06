# Installation

This page covers production install and local development install.

## Requirements

Production:

- Linux server
- Docker
- DNS record pointing at the server if using HTTPS
- Outbound access to upstream AI providers
- Enough disk for MongoDB data and backups

Local development:

- Bun `>=1.2`
- Docker and Docker Compose
- Git

TokenPanel uses Bun only. Do not use npm, yarn, pnpm, or Node package scripts for this project.

## Production install

Run the installer on the server:

```bash
curl -fsSL https://raw.githubusercontent.com/tokenpanel/tokenpanel/refs/heads/main/manager/get.tokenpanel.sh | sudo bash
```

After the branded installer endpoint is available, this is equivalent:

```bash
curl -fsSL https://get.tokenpanel.sh | sudo bash
```

Installer behavior:

- Installs Docker if missing.
- Clones TokenPanel into `/opt/tokenpanel`.
- Stores config in `/etc/tokenpanel`.
- Stores MongoDB data, backups, and certificates in `/var/tokenpanel/shared`.
- Runs an interactive setup wizard.
- Creates a Docker-based production deployment.

After install:

```bash
tokenpanel status
tokenpanel logs -f
tokenpanel backup
tokenpanel update
```

## Manual production install

Use this when you do not want to pipe the installer script:

```bash
git clone https://github.com/tokenpanel/tokenpanel /opt/tokenpanel
cd /opt/tokenpanel/manager
sudo bin/tokenpanel-setup
```

The setup wizard collects:

- Domain
- HTTPS mode
- MongoDB credentials
- App secrets
- Admin/bootstrap settings
- Systemd service preference

## Local development install

From repo root:

```bash
bun install
cp -f .env.example .env
bun run docker:start
```

Local URLs:

- Admin panel: `http://localhost:5173`
- API: `http://localhost:3000`
- Health check: `http://localhost:3000/health`

Useful commands:

```bash
bun run docker:start
bun run docker:stop
bun run docker:restart
bun run docker:logs
bun run docker:ps
```

`bun run docker:reset` wipes local MongoDB data:

```bash
bun run docker:reset
```

Use reset only when you want a fresh local database.

## Local production profile

The dev profile runs admin and API as separate services:

- API: `:3000`
- Admin Vite server: `:5173`

The prod profile serves built admin assets from the API service on one port:

```bash
bun run docker:prod
```

Then use:

```bash
curl http://localhost:3000/health
```

## Environment variables

Copy `.env.example` to `.env`.

Required:

- `MONGODB_URI` - MongoDB connection string for non-Docker local dev.
- `MONGODB_DB` - database name.
- `JWT_SECRET` - secret used for admin JWT signing and provider API-key encryption.

Common:

- `PORT` - API port, default `3000`.
- `MONGO_USER` - Docker Mongo root username.
- `MONGO_PASS` - Docker Mongo root password.
- `MONGO_USER_URI` - URL-encoded Mongo username for Docker Compose.
- `MONGO_PASS_URI` - URL-encoded Mongo password for Docker Compose.
- `MONGO_HOST_PORT` - host MongoDB port, default `27017`.
- `ADMIN_HOST_PORT` - host Vite admin port, default `5173`.
- `CORS_ORIGINS` - comma-separated allowed origins for admin/API cross-origin deployments.

Generate a strong `JWT_SECRET`:

```bash
bun -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Important: changing `JWT_SECRET` invalidates existing admin JWTs and changes the encryption key used for provider API keys at rest. Treat it as persistent production secret material.

## MongoDB replica set requirement

TokenPanel uses MongoDB transactions for billing settlement and migrations. MongoDB must run as a replica set.

Docker Compose handles this automatically using a single-node replica set named `rs0`.

For non-Docker local dev:

```bash
mongod --replSet rs0
mongosh --eval 'rs.initiate({_id:"rs0",members:[{_id:0,host:"localhost:27017"}]})'
```

## First-run setup

Check setup status:

```bash
curl http://localhost:3000/admin/auth/status
```

Response before any admin user exists:

```json
{
  "needsSetup": true
}
```

Create first admin user:

```bash
curl http://localhost:3000/admin/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "adminEmail": "admin@example.com",
    "adminUsername": "admin",
    "password": "change-this-password",
    "confirmPassword": "change-this-password"
  }'
```

This creates:

- First admin user.
- Default organization named `default`.
- Admin JWT scoped to that organization.

After first-run setup, additional users should join through invites.

## Smoke test

Health:

```bash
curl http://localhost:3000/health
```

Expected:

```json
{
  "status": "ok"
}
```

API route typo check:

```bash
curl http://localhost:3000/not-real \
  -H "Accept: application/json"
```

Expected:

```json
{
  "error": "not_found"
}
```
