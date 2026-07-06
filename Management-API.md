# Management API

The Management API is for self-hosters and operators automating TokenPanel administration.

It is not the customer-facing API. Do not expose Management API tokens to untrusted client applications.

Base URL:

```text
https://your-tokenpanel-domain.example
```

Local dev:

```text
http://localhost:3000
```

Auth after setup:

```http
Authorization: Bearer <admin_jwt>
```

## Roles

Roles are per organization membership:

- `admin` - can create, update, and delete operational resources.
- `member` - can read many operational resources but cannot perform admin-only mutations.

The active organization is carried by the JWT. Use `POST /admin/organizations/switch` to switch and receive a new JWT.

## Auth and setup

### GET /admin/auth/status

Returns whether first-run setup is required.

```bash
curl http://localhost:3000/admin/auth/status
```

Response:

```json
{
  "needsSetup": true
}
```

### POST /admin/auth/signup

Creates the first admin user and default organization. Only works when zero users exist.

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

Request:

- `adminEmail` - email, max 254.
- `adminUsername` - 3 to 60 chars, letters/numbers/underscore/dot/hyphen.
- `password` - 8 to 256 chars.
- `confirmPassword` - must match.

Response `201`:

```json
{
  "token": "<jwt>",
  "user": {
    "id": "66f...",
    "username": "admin",
    "email": "admin@example.com",
    "role": "admin",
    "status": "active",
    "memberships": [
      { "organizationId": "66f...", "role": "admin" }
    ],
    "activeOrganizationId": "66f..."
  },
  "organization": {
    "id": "66f...",
    "name": "default",
    "slug": "default"
  }
}
```

Errors:

- `409 setup_already_complete`
- `409 username_or_email_taken`
- `422 validation_error`
- `500 server_misconfigured`

### POST /admin/auth/login

```bash
curl http://localhost:3000/admin/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "admin",
    "password": "change-this-password"
  }'
```

Request:

- `username` - 1 to 60 chars.
- `password` - 1 to 256 chars.

Response:

```json
{
  "token": "<jwt>",
  "user": {
    "id": "66f...",
    "username": "admin",
    "email": "admin@example.com",
    "status": "active",
    "role": "admin",
    "memberships": [
      { "organizationId": "66f...", "role": "admin" }
    ],
    "activeOrganizationId": "66f...",
    "createdAt": "2026-01-01T00:00:00.000Z",
    "updatedAt": "2026-01-01T00:00:00.000Z"
  }
}
```

Errors:

- `401 invalid_credentials`
- `403 forbidden` with `message: "user disabled"`
- `429 too_many_attempts`
- `500 server_misconfigured`

### POST /admin/auth/logout

Requires auth. Stateless logout helper.

Response:

```json
{
  "ok": true
}
```

### GET /admin/auth/me

Requires auth. Returns current user and active organization role.

### PATCH /admin/auth/me

Requires auth. Updates current user's email.

Request:

```json
{
  "email": "new-admin@example.com"
}
```

Errors:

- `409 email_taken`

### POST /admin/auth/password

Requires auth. Changes current user's password.

Request:

```json
{
  "currentPassword": "old-password",
  "newPassword": "new-password-123",
  "confirmNewPassword": "new-password-123"
}
```

Rules:

- New password minimum 8 chars.
- Confirmation must match.
- New password must differ from current password.

### POST /admin/auth/accept-invite

Accepts an invite token. Does not require existing JWT.

Request:

```json
{
  "token": "invite-token",
  "username": "newuser",
  "password": "password-123"
}
```

Response `201`:

```json
{
  "token": "<jwt>",
  "user": {
    "id": "66f...",
    "username": "newuser",
    "email": "invited@example.com",
    "role": "member",
    "status": "active",
    "memberships": [
      { "organizationId": "66f...", "role": "member" }
    ],
    "activeOrganizationId": "66f..."
  }
}
```

Existing users are matched by invited email. They must provide their existing password. Their existing roles in other organizations are not changed.

Errors:

- `401 invalid_credentials`
- `403 forbidden`
- `404 invalid_or_expired`
- `409 username_or_email_taken`
- `410 expired`
- `429 too_many_attempts`

## Organizations

All organization routes require admin JWT auth unless stated otherwise.

### GET /admin/organizations

Lists organizations where current user is a member.

Response:

```json
{
  "items": [
    {
      "id": "66f...",
      "name": "Acme AI",
      "slug": "acme-ai",
      "ownerId": "66f...",
      "defaultCurrency": "USD",
      "role": "admin",
      "createdAt": "2026-01-01T00:00:00.000Z",
      "updatedAt": "2026-01-01T00:00:00.000Z"
    }
  ],
  "activeOrganizationId": "66f..."
}
```

### POST /admin/organizations

Creates a new organization. Any authenticated user can create one. Creator becomes owner and admin. Response includes a new JWT scoped to the new organization.

Request:

```json
{
  "name": "Acme AI",
  "slug": "acme-ai",
  "defaultCurrency": "USD"
}
```

Fields:

- `name` - required, 1 to 120 chars.
- `slug` - optional, lowercase letters/numbers/hyphen, 1 to 60 chars. Generated from name if omitted.
- `defaultCurrency` - optional uppercase 3-letter currency, default `USD`.

### GET /admin/organizations/:id

Returns organization if current user is a member.

### PATCH /admin/organizations/:id

Requires admin role in target organization.

Request:

```json
{
  "name": "Acme AI",
  "slug": "acme",
  "defaultCurrency": "USD"
}
```

Errors:

- `403 forbidden`
- `404 not_found`
- `409 slug_taken`

### DELETE /admin/organizations/:id

Owner only. Refused if organization has providers, customers, models, plans, or API keys.

Response:

```json
{
  "ok": true
}
```

Errors:

- `403 forbidden` with `reason: "not_owner"`
- `409 last_org`
- `409 org_not_empty`

`org_not_empty` includes counts:

```json
{
  "error": "org_not_empty",
  "counts": {
    "providers": 1,
    "customers": 2,
    "models": 1,
    "plans": 1,
    "apiKeys": 3
  }
}
```

### POST /admin/organizations/switch

Switches active organization and returns a new JWT.

Request:

```json
{
  "organizationId": "66f..."
}
```

Response:

```json
{
  "token": "<jwt>",
  "role": "admin",
  "activeOrganizationId": "66f...",
  "organization": {
    "id": "66f...",
    "name": "Acme AI",
    "slug": "acme-ai",
    "ownerId": "66f...",
    "defaultCurrency": "USD",
    "role": "admin",
    "createdAt": "2026-01-01T00:00:00.000Z",
    "updatedAt": "2026-01-01T00:00:00.000Z"
  }
}
```

## Providers

Provider credentials are encrypted at rest. API keys are never returned by read endpoints.

### GET /admin/providers/adapters

Lists registered provider adapters.

Response:

```json
{
  "items": ["openai-compatible", "anthropic-compatible"]
}
```

### GET /admin/providers

Lists providers in active organization.

Response:

```json
{
  "items": [
    {
      "_id": "66f...",
      "organizationId": "66f...",
      "name": "OpenAI",
      "sdkType": "openai-compatible",
      "baseUrl": "https://api.openai.com/v1",
      "providerOrg": null,
      "headers": {},
      "active": true,
      "metadata": {},
      "createdAt": "2026-01-01T00:00:00.000Z",
      "updatedAt": "2026-01-01T00:00:00.000Z",
      "hasApiKey": true
    }
  ]
}
```

### POST /admin/providers

Requires admin role.

Request:

```json
{
  "name": "OpenAI",
  "sdkType": "openai-compatible",
  "apiKey": "sk-...",
  "baseUrl": "https://api.openai.com/v1",
  "providerOrg": null,
  "headers": {},
  "metadata": {}
}
```

Fields:

- `name` - 1 to 120 chars.
- `sdkType` - `openai-compatible`, `anthropic-compatible`, or future `plugin:<id>`.
- `apiKey` - provider API key, 1 to 400 chars.
- `baseUrl` - upstream API base URL.
- `providerOrg` - optional provider organization header value.
- `headers` - optional extra upstream headers.
- `metadata` - optional arbitrary JSON object.

Errors:

- `422 unknown_sdk_type`

### GET /admin/providers/:id

Reads one provider. API key is masked.

### PATCH /admin/providers/:id

Requires admin role. Partial update.

Request:

```json
{
  "name": "OpenAI primary",
  "apiKey": "sk-new",
  "active": true
}
```

Updating `apiKey` re-encrypts stored credential.

### DELETE /admin/providers/:id

Requires admin role. Deletes provider only if no model entries reference it.

Errors:

- `409 provider_in_use`

### GET /admin/providers/:id/discover-models

Requires admin role. Calls upstream provider adapter, returns discovered models, and upserts them into local model catalog.

Response:

```json
{
  "items": [
    {
      "upstreamModelId": "gpt-4o-mini",
      "displayName": "gpt-4o-mini",
      "limits": { "context": 128000 },
      "modalities": { "input": ["text"], "output": ["text"] },
      "raw": {}
    }
  ]
}
```

Errors:

- `422 unknown_sdk_type`
- `502 upstream_error`

### GET /admin/providers/:id/models

Returns cached model catalog entries for the provider.

## Catalog sources

Catalog sources are public/reference model catalogs, separate from live provider adapters. They help operators pre-fill model metadata and pricing.

### GET /admin/catalog-sources

Response:

```json
{
  "items": [
    {
      "id": "models-dev",
      "displayName": "models.dev"
    }
  ]
}
```

### GET /admin/catalog-sources/:id/models

Fetches mapped models for a catalog source. Backend caches source fetches in memory.

Response:

```json
{
  "items": [
    {
      "sourceId": "models-dev",
      "upstreamModelId": "openai/gpt-4o-mini",
      "displayName": "GPT-4o mini",
      "subProvider": "openai",
      "reasoning": false,
      "toolCall": true,
      "limits": { "context": 128000 },
      "modalities": { "input": ["text"], "output": ["text"] },
      "status": "ga",
      "cost": {
        "inputMinorPerMillion": 15,
        "outputMinorPerMillion": 60
      }
    }
  ]
}
```

Errors:

- `404 not_found`
- `502 upstream_error`

## Models

A model is a customer-facing alias backed by one or more provider entries.

### GET /admin/models

Lists models in active organization.

### POST /admin/models

Requires admin role.

Request:

```json
{
  "aliasId": "default-chat",
  "displayName": "Default Chat",
  "description": "Primary chat model",
  "entries": [
    {
      "providerId": "66f...",
      "upstreamModelId": "gpt-4o-mini",
      "priority": 0,
      "active": true
    }
  ],
  "reasoning": false,
  "toolCall": true,
  "structuredOutput": true,
  "temperature": true,
  "attachment": false,
  "limits": {
    "context": 128000,
    "output": 4096
  },
  "modalities": {
    "input": ["text"],
    "output": ["text"]
  },
  "status": "ga",
  "price": {
    "inputMinorPerMillion": 300,
    "outputMinorPerMillion": 1200
  },
  "marginBps": 0,
  "currency": "USD",
  "metadata": {}
}
```

Important fields:

- `aliasId` - customer-facing model ID. Lowercase letters, numbers, underscore, hyphen. Max 80.
- `entries` - provider fallback chain. Minimum one entry.
- `entries[].providerId` - existing provider in active org.
- `entries[].upstreamModelId` - model ID sent to upstream provider.
- `entries[].priority` - lower is tried first.
- `entries[].active` - inactive entries are skipped.
- `entries[].cost` - optional cost override.
- `entries[].price` - optional price override.
- `price` - default customer price for this model.
- `currency` - uppercase 3-letter code.

Errors:

- `400 provider_not_found`

### GET /admin/models/:id

Reads one model by Mongo ID.

### PATCH /admin/models/:id

Requires admin role. Partial update.

Request example:

```json
{
  "displayName": "Default Chat v2",
  "active": true,
  "price": {
    "inputMinorPerMillion": 250,
    "outputMinorPerMillion": 1000
  }
}
```

If `entries` is supplied, all referenced providers must exist in the active organization.

### DELETE /admin/models/:id

Requires admin role. Deletes the model.

### PATCH /admin/models/:id/fallbacks

Requires admin role. Reorders existing entries by stable entry ID.

Request:

```json
{
  "entries": [
    { "id": "entry-a", "priority": 0 },
    { "id": "entry-b", "priority": 1 }
  ]
}
```

Errors:

- `400 entry_not_found`

### POST /admin/models/:id/entries

Requires admin role. Adds one provider entry.

Request:

```json
{
  "providerId": "66f...",
  "upstreamModelId": "claude-sonnet",
  "priority": 1,
  "active": true,
  "price": {
    "inputMinorPerMillion": 300,
    "outputMinorPerMillion": 1500
  }
}
```

### DELETE /admin/models/:id/entries/:entryId

Requires admin role. Removes one provider entry.

Errors:

- `404 entry_not_found`
- `409 last_entry`

## Customers

Customers are billable end accounts. Public API calls are billed to customers.

### GET /admin/customers

Query parameters:

- `limit` - default 50, max 500.
- `skip` - default 0.
- `status` - `active`, `suspended`, or `closed`.
- `q` - search name or email, max 160 chars.

Response:

```json
{
  "items": [
    {
      "_id": "66f...",
      "organizationId": "66f...",
      "externalId": "cus_123",
      "name": "Acme Customer",
      "email": "customer@example.com",
      "balance": {
        "amountMinor": 5000,
        "currency": "USD"
      },
      "status": "active",
      "metadata": {},
      "createdAt": "2026-01-01T00:00:00.000Z",
      "updatedAt": "2026-01-01T00:00:00.000Z"
    }
  ],
  "total": 1
}
```

### POST /admin/customers

Requires admin role.

Request:

```json
{
  "externalId": "cus_123",
  "name": "Acme Customer",
  "email": "customer@example.com",
  "startingBalance": {
    "amountMinor": 5000,
    "currency": "USD"
  },
  "metadata": {
    "planSource": "import"
  }
}
```

Errors:

- `409 duplicate_external_id_or_email`

### GET /admin/customers/:id

Reads one customer.

### PATCH /admin/customers/:id

Requires admin role. Partial update.

Request:

```json
{
  "name": "New Name",
  "email": "new@example.com",
  "status": "suspended",
  "metadata": {}
}
```

Status values:

- `active`
- `suspended`
- `closed`

### DELETE /admin/customers/:id

Requires admin role. Soft-closes customer by setting `status` to `closed`.

Response:

```json
{
  "ok": true,
  "status": "closed"
}
```

### POST /admin/customers/:id/balance

Requires admin role. Adds a balance ledger entry and updates customer balance.

Request:

```json
{
  "amountMinor": 2500,
  "currency": "USD",
  "reason": "topup",
  "note": "Manual prepaid credit"
}
```

Reasons:

- `topup`
- `adjustment`
- `refund`

`amountMinor` can be positive or negative.

Response `201`:

```json
{
  "customer": {},
  "adjustment": {}
}
```

### GET /admin/customers/:id/balance-history

Query parameters:

- `limit` - default 50, max 500.
- `skip` - default 0.

Returns balance adjustments sorted newest first.

### POST /admin/customers/:id/subscribe

Requires admin role. Creates an active subscription for a customer.

Request:

```json
{
  "planId": "66f..."
}
```

Rules:

- Plan must exist in active organization.
- Plan must be active.
- Customer must not already have an active or trialing subscription.

Errors:

- `404 plan_not_found`
- `409 plan_not_active`
- `409 subscription_already_active`

### GET /admin/customers/:id/subscription

Returns active or trialing subscription plus plan.

Response:

```json
{
  "subscription": {},
  "plan": {}
}
```

Returns `404 not_found` if no active/trialing subscription exists.

### GET /admin/customers/:id/usage

Aggregates usage records by model.

Query parameters:

- `from` - optional ISO datetime.
- `to` - optional ISO datetime.

Response:

```json
{
  "totalRequests": 12,
  "totalTokens": 25000,
  "totalCostMinor": 400,
  "totalPriceMinor": 900,
  "currency": "USD",
  "byModel": [
    {
      "modelAliasId": "default-chat",
      "requests": 12,
      "tokens": 25000,
      "costMinor": 400,
      "priceMinor": 900
    }
  ]
}
```

## Plans

Plans define subscription settings, included credit/tokens, and default rate limits.

### GET /admin/plans

Lists plans in active organization.

### POST /admin/plans

Requires admin role.

Request:

```json
{
  "name": "Starter",
  "description": "Starter API plan",
  "price": {
    "amountMinor": 2900,
    "currency": "USD"
  },
  "interval": "month",
  "intervalCount": 1,
  "includedCredit": {
    "amountMinor": 1000,
    "currency": "USD"
  },
  "includedTokens": 1000000,
  "rateLimits": [
    {
      "windowSeconds": 86400,
      "dimension": "requests",
      "capValue": 10000,
      "scope": "customer",
      "active": true
    }
  ]
}
```

Fields:

- `interval` - `day`, `week`, `month`, or `year`.
- `intervalCount` - positive integer, default 1.
- `includedCredit` - optional, defaults to 0 USD.
- `includedTokens` - optional, defaults to 0.
- `rateLimits` - optional array, defaults to empty.

### GET /admin/plans/:id

Reads one plan.

### PATCH /admin/plans/:id

Requires admin role. Partial update.

### DELETE /admin/plans/:id

Requires admin role. Soft-deactivates plan by setting `active` to `false`.

Response:

```json
{
  "ok": true
}
```

## API keys

Customer API keys authenticate public `/v1/*` calls. Raw key is returned only once when created.

### GET /admin/api-keys

Query parameters:

- `customerId` - optional filter.

Response:

```json
{
  "items": [
    {
      "_id": "66f...",
      "organizationId": "66f...",
      "customerId": "66f...",
      "name": "Production key",
      "prefix": "tp_live_abcd",
      "modelWhitelist": [],
      "status": "active",
      "lastUsedAt": null,
      "createdAt": "2026-01-01T00:00:00.000Z",
      "updatedAt": "2026-01-01T00:00:00.000Z",
      "hasKey": true
    }
  ]
}
```

### POST /admin/api-keys

Requires admin role.

Request:

```json
{
  "customerId": "66f...",
  "name": "Production key",
  "modelWhitelist": ["default-chat", "fast-chat"]
}
```

Fields:

- `customerId` - customer in active organization.
- `name` - display name.
- `modelWhitelist` - optional array of model aliases. Empty or omitted means all active org models.

Response `201`:

```json
{
  "apiKey": {
    "_id": "66f...",
    "organizationId": "66f...",
    "customerId": "66f...",
    "name": "Production key",
    "prefix": "tp_live_abcd",
    "modelWhitelist": ["default-chat"],
    "status": "active",
    "lastUsedAt": null,
    "createdAt": "2026-01-01T00:00:00.000Z",
    "updatedAt": "2026-01-01T00:00:00.000Z",
    "hasKey": true
  },
  "key": "tp_live_abcd..."
}
```

Store `key` immediately. TokenPanel stores only the hash and cannot show the full key later.

Errors:

- `400 invalid_customer_id`
- `404 customer_not_found`

### GET /admin/api-keys/:id

Reads one key without raw secret.

### PATCH /admin/api-keys/:id

Requires admin role.

Request:

```json
{
  "name": "New label",
  "modelWhitelist": ["default-chat"],
  "status": "active"
}
```

Status values:

- `active`
- `revoked`

### DELETE /admin/api-keys/:id

Requires admin role. Revokes key by setting status to `revoked`.

Response:

```json
{
  "ok": true,
  "status": "revoked"
}
```

## Invites

Invites add users to the active organization.

### GET /admin/invites

Requires admin role. Lists invites without token hashes.

### POST /admin/invites

Requires admin role.

Request:

```json
{
  "email": "teammate@example.com",
  "role": "member",
  "ttlHours": 168
}
```

Fields:

- `email` - invited email.
- `role` - `admin` or `member`, default `member`.
- `ttlHours` - positive integer, max 720, default 168.

Response `201`:

```json
{
  "invite": {
    "_id": "66f...",
    "organizationId": "66f...",
    "invitedBy": "66f...",
    "email": "teammate@example.com",
    "role": "member",
    "status": "pending",
    "acceptedAt": null,
    "expiresAt": "2026-01-08T00:00:00.000Z",
    "createdAt": "2026-01-01T00:00:00.000Z",
    "updatedAt": "2026-01-01T00:00:00.000Z"
  },
  "token": "invite-token"
}
```

Store or send `token` immediately. TokenPanel stores only a hash.

### DELETE /admin/invites/:id

Requires admin role. Revokes pending invite.

Response:

```json
{
  "ok": true
}
```

## Omitted dashboard route

The admin playground route is intentionally not documented as a stable operator API. Use public `/v1/*` endpoints for AI calls and Management API endpoints for setup/administration.
