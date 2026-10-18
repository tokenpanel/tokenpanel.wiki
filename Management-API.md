# Management and Admin APIs

TokenPanel exposes **two operator automation surfaces**:

1. **Management API** under `/api/management/*` — server-to-server automation with **management API keys** (`tp_mgmt_...`) and fine-grained scopes.
2. **Admin API** under `/admin/*` — full operator/admin panel control with **user JWTs** (admin or member roles, plus optional fine-grained panel permissions for members).

Do not expose management keys or admin JWTs to untrusted client applications.

Base URL:

```text
https://your-tokenpanel-domain.example
```

Local dev:

```text
http://localhost:3000
```

## Which surface to use

| Task | Surface | Auth |
| --- | --- | --- |
| First-run setup, login, invites, org switch | Admin API | Admin/member JWT |
| Create providers, models, plans, customer API keys | Admin API | JWT + panel permissions (admin has all) |
| Create/revoke management keys | Admin API | JWT + `management_keys:write` (scope grants limited by actor permissions) |
| External system: create customers, top up, subscribe | Management API | `tp_mgmt_` key + scopes |
| External system: list models, customers, usage | Management API | `tp_mgmt_` key + scopes |
| Call `/v1/chat/completions` or `/v1/messages` as automation | Public API | `tp_mgmt_` key + `chat:write` (optional `customerEmail`) |
| Customer-facing apps | Public API | `tp_live_` customer key |

Provider, model, plan **writes**, user invites, and org membership remain on the **Admin API**. The Management API deliberately does not expose those mutations.

---

# Management API (`/api/management/*`)

Server-to-server operator automation. Every request is scoped to the organization bound to the management key. Organization ID is never taken from the request body or path for authorization — cross-org access is structurally impossible.

Routes are mounted at `/api/management` (for example `GET /api/management/customers`).

## Auth

```http
Authorization: Bearer tp_mgmt_your_management_key
```

Create keys with `POST /admin/management-keys` (JWT with `management_keys:write`). The full key is shown **once**.

Auth behavior:

- Missing, malformed, invalid, revoked, or throttled key → `401` `{ "error": "unauthorized" }` (may include `Retry-After` when throttled).
- Customer `tp_live_` keys on `/api/management/*` → `401` (not `403`), so callers cannot enumerate management endpoints.
- Valid key missing a required scope → `403` `{ "error": "forbidden", "reason": "missing_scope" }` (resource existence is not leaked).

### Error format and versions

The bodies above and the error codes listed per route are **version 1**, which stays unchanged for existing integrations. Send `TokenPanel-Version: 2` to get the standard format instead:

```json
{
  "error": {
    "code": "missing_scope",
    "message": "The API key is missing a required scope.",
    "details": { "scope": "balances:write" }
  }
}
```

In version 2 every code has one fixed status, validation failures are `400 validation_error` with `details.issues`, and messages are written for people. Successful responses are the same in both versions. Code table and migration notes: [Errors](Errors).

## Scopes

Scopes are an explicit allow-list. There are **no wildcards**. Grant only what each integration needs.

| Scope | Group | Grants |
| --- | --- | --- |
| `models:read` | Models | List models (all or active); read model capability/pricing DTO |
| `customers:read` | Customers | List/get customers; read subscription, limits, budgets |
| `customers:write` | Customers | Create/update customer; close customer; change status via PATCH |
| `balances:read` | Balances | Include `balance` on customer reads; read balance history |
| `balances:write` | Balances | Top up / adjust / refund |
| `usage:read` | Usage | Per-customer usage summary |
| `plans:read` | Plans | List/get subscription plans |
| `subscriptions:write` | Plans | Assign a plan (create active subscription) |
| `chat:write` | Chat | Call `/v1/chat/completions` and `/v1/messages` with this key |

Notes:

- `customers:read` alone **redacts** the `balance` field on customer objects. Include `balances:read` to see balances.
- New customers always start at **zero balance**. Credit funds after create with `POST .../balance` (`balances:write`). The create body does **not** accept `startingBalance`.
- Scope definitions live in `@tokenpanel/contracts` (`MANAGEMENT_SCOPE_DEFINITIONS`). There is no `/admin/management-keys/__scopes/meta` endpoint; use the contract list or the admin UI.

## Models

### GET /api/management/models

Requires `models:read`.

Lists **all** models in the key's organization (active and inactive). Each item is a capability/pricing DTO (no provider entries or internal Mongo IDs beyond what the DTO exposes).

### GET /api/management/models/active

Requires `models:read`.

Lists **active** models only.

Response shape (both list endpoints):

```json
{
  "items": [
    {
      "aliasId": "default-chat",
      "displayName": "Default Chat",
      "description": null,
      "reasoning": false,
      "toolCall": true,
      "structuredOutput": true,
      "temperature": true,
      "attachment": false,
      "limits": { "context": 128000, "output": 4096 },
      "modalities": { "input": ["text"], "output": ["text"] },
      "status": "ga",
      "price": {
        "inputUnitsPerMillion": 300,
        "outputUnitsPerMillion": 1200
      },
      "currency": "USD",
      "active": true,
      "metadata": {
        "intelligence": "high",
        "modelCost": "tier-2"
      }
    }
  ]
}
```

Fields:

- `aliasId` - customer-facing model alias (same value as `id` on `GET /v1/models`).
- `displayName` - human-readable name.
- `description` - optional description, or `null`.
- `reasoning`, `toolCall`, `structuredOutput`, `temperature`, `attachment` - capability flags. See [Data Formats](Data-Formats#model-capabilities).
- `limits` - context/input/output token caps. See [Data Formats](Data-Formats#model-limits).
- `modalities` - supported input/output modalities.
- `status` - `alpha` | `beta` | `deprecated` | `ga`.
- `price` - token price schedule (integer currency units per 1M tokens).
- `currency` - uppercase ISO 4217 code.
- `active` - whether the model is active.
- `metadata` - operator-defined string key/value map (may be empty). Exposed so management-key consumers can read product information such as `intelligence` or `modelCost`. Constraints: see [Data Formats](Data-Formats#model-metadata).

Omitted from this DTO: provider `entries`, `marginBps`, Mongo IDs, and timestamps.

### GET /api/management/models/:id

Requires `models:read`.

Returns one model capability DTO by **Mongo ObjectId** (not alias). Invalid or missing id → `404 not_found`.

To resolve by customer-facing alias, list models and match `aliasId`.

## Customers (read)

### GET /api/management/customers

Requires `customers:read`.

Query parameters:

- `limit` - default 50, max 500.
- `skip` - default 0.
- `status` - optional `active`, `suspended`, or `closed`.
- `q` - optional search on name or email (case-insensitive substring), max 160 chars.
- `email` - optional **exact** email match. Validated and lowercased like stored customer emails (max 254 chars). Returns zero or one customer for an email-only lookup; combines (AND) with `status` and takes precedence over substring semantics when both `email` and `q` are given. Use this instead of `q` for machine lookups — `q` is capped at 160 chars while valid emails reach 254.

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
        "amountUnits": 5000,
        "reservedUnits": 0,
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

If the key lacks `balances:read`, each item omits `balance`.

For an exact email lookup:

```http
GET /api/management/customers?email=customer@example.com
```

The match is scoped to the key's organization and is exact after lowercasing — `ada@example.com` does not match `ada@example.commerce`. Emails are unique per organization, so an email-only lookup returns at most one item.

### GET /api/management/customers/:id

Requires `customers:read`.

Returns one customer in the key's organization. Invalid ObjectId or missing customer → `404 not_found`. Balance redacted without `balances:read`.

### GET /api/management/customers/:id/subscription

Requires `customers:read`.

Returns the customer's **active** subscription plus plan document.

```json
{
  "subscription": { },
  "plan": { }
}
```

`404 not_found` if no active subscription exists. `plan` may be `null` if the plan row is missing.

### GET /api/management/customers/:id/limits

Requires `customers:read`.

Returns `{ "items": [ ... ] }` of customer-specific rate-limit override documents.

### GET /api/management/customers/:id/budgets

Requires `customers:read`.

Returns `{ "items": [ ... ] }` of customer budget documents.

### GET /api/management/customers/:id/balance/history

Requires `balances:read`.

Query parameters:

- `limit` - default 50, max 500.
- `skip` - default 0.

Returns ledger rows newest first:

```json
{
  "items": [ ],
  "total": 0
}
```

Balance is also available on the customer document when the key has `balances:read` (there is no separate `GET .../balance` endpoint).

## Customers (write)

### POST /api/management/customers

Requires `customers:write`.

Request:

```json
{
  "externalId": "cus_123",
  "name": "Acme Customer",
  "email": "customer@example.com",
  "metadata": {
    "source": "billing-system"
  }
}
```

Fields:

- `name` - required, 1 to 160 chars.
- `externalId` - optional, max 128.
- `email` - optional; stored lowercased.
- `metadata` - optional string-keyed map.

Behavior:

- Status is always `active` on create.
- Balance always starts at `{ "amountUnits": 0, "reservedUnits": 0, "currency": "USD" }`.
- `startingBalance` is **rejected** (strict body). Credit via `POST .../balance` after create.
- Duplicate `externalId` or `email` within the org → `409 duplicate_external_id_or_email`.

Response `201`: customer document (`balance` redacted unless key also has `balances:read`).

### PATCH /api/management/customers/:id

Requires `customers:write`.

Partial update. Body fields:

- `externalId` (nullable)
- `name`
- `email` (nullable; lowercased)
- `status` - `active` | `suspended` | `closed`
- `metadata`

Use this endpoint for status transitions (there is no separate `POST .../status` route).

Duplicate external ID/email within org → `409 duplicate_external_id_or_email`.

### DELETE /api/management/customers/:id

Requires `customers:write`.

Soft-closes the customer (`status: "closed"`).

Response:

```json
{
  "ok": true,
  "status": "closed"
}
```

## Balances

### POST /api/management/customers/:id/balance

Requires `balances:write`.

```json
{
  "amountMicros": 25000000,
  "currency": "USD",
  "reason": "topup",
  "note": "Invoice #1042"
}
```

Fields:

- `amountMicros` - required integer amount in micros (1 micro = 0.000001 currency unit; positive or negative).
- `currency` - required uppercase 3-letter code; validated but **ignored for writes** (see below).
- `reason` - `topup` (default), `adjustment`, or `refund`.
- `note` - optional, max 280 chars. TokenPanel appends management-key provenance for audit.

Rules:

- Organizations are **single-currency**: the adjustment uses the customer's existing balance currency (kept aligned with the org's default currency on create), so the request `currency` never causes a rejection.
- Ledger insert and balance update run in one transaction.

#### Optional idempotency (application-neutral)

Send an `Idempotency-Key` header to make balance adjustments safe to retry:

```http
POST /api/management/customers/66f.../balance
Idempotency-Key: order-8f14e45f
Content-Type: application/json

{ "amountMicros": 25000000, "reason": "topup", "note": "Invoice #1042" }
```

- The header is **optional**. Requests without it are independent operations.
- The key is an **opaque string** supplied by the calling application (1-128 chars, non-blank). TokenPanel never parses or assigns meaning to its contents — no prefix or structure is required.
- Keys are unique **within the organization** of the management key. Applications sharing an organization should choose distinct key namespaces (for example by prefixing with their own application identifier).
- **Replay:** the same key with the same monetary operation — same customer, amount, effective currency, and reason — returns the original adjustment (`200`) without incrementing the balance again. Safe for sequential and concurrent retries.
- **Conflict:** reusing a key with a *different* customer, amount, effective currency, or reason → `409 idempotency_key_reused`; balances are unchanged.
- `note` is audit metadata and is **excluded from operation identity**: a retry may carry a different note and still receives the original adjustment (with the original note).
- Malformed keys (blank, or longer than 128 chars) → `400 invalid_idempotency_key`.

Response `200`:

```json
{
  "customer": { },
  "adjustment": { }
}
```

`customer.balance` is redacted unless the key also has `balances:read`.

## Plans and subscriptions


### GET /api/management/plans

Requires `plans:read`.

Lists subscription plans in the organization.

```json
{
  "items": [ ]
}
```

### GET /api/management/plans/:id

Requires `plans:read`.

Returns one plan by Mongo ObjectId. Missing → `404 not_found`.

### POST /api/management/customers/:id/subscription

Requires `subscriptions:write`.

```json
{
  "planId": "66f..."
}
```

Rules:

- Customer must exist in the key's org.
- Plan must exist in the same org (`404 plan_not_found`).
- Plan must be active (`409 plan_not_active`).
- Customer must not already have an active subscription (`409 subscription_already_active`, may include `subscriptionId`).

Creates an active subscription with `periodStart` now and `periodEnd` from plan `interval` / `intervalCount` (`day`, `week`, `month`, `year`).

Response `201`: subscription document.

## Usage

### GET /api/management/customers/:id/usage

Requires `usage:read`.

Query parameters:

- `from` - optional ISO 8601 datetime.
- `to` - optional ISO 8601 datetime.

Aggregates usage records by model alias:

```json
{
  "totalRequests": 12,
  "totalTokens": 25000,
  "totalCostUnits": 400,
  "totalPriceUnits": 900,
  "currency": "USD",
  "byModel": [
    {
      "modelAliasId": "default-chat",
      "requests": 12,
      "tokens": 25000,
      "costUnits": 400,
      "priceUnits": 900
    }
  ]
}
```

## Management keys on public `/v1/*`

A management key may also call the public AI surface when granted `chat:write`.

```http
Authorization: Bearer tp_mgmt_...
```

### Model list

`GET /v1/models` accepts a management key with **`models:read` or `chat:write`**. Management keys have no per-key model whitelist; all active org models are returned.

### Chat and messages

`POST /v1/chat/completions` and `POST /v1/messages` require `chat:write`.

Optional body field (management keys only; ignored for customer keys; stripped before upstream):

```json
{
  "model": "default-chat",
  "customerEmail": "customer@example.com",
  "messages": [
    { "role": "user", "content": "Hello" }
  ]
}
```

Attribution modes:

| Mode | When | Billing / limits |
| --- | --- | --- |
| Internal | no `customerEmail` | Usage recorded for audit; **no** customer debit; **no** rate-limit counters |
| Attributed | valid `customerEmail` in the key's org | Bills that customer; full preflight (balance + rate limits) |

Errors for management chat:

- missing `chat:write` → `403` missing scope
- unknown email in org → `404` customer not found
- inactive customer → `403` customer inactive

Email matching is case-insensitive and org-scoped.

Example (attributed chat):

```bash
curl http://localhost:3000/v1/chat/completions \
  -H "Authorization: Bearer $MGMT_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "default-chat",
    "customerEmail": "customer@example.com",
    "messages": [{ "role": "user", "content": "Hello" }],
    "max_tokens": 128
  }'
```

## Management API curl sketch

```bash
BASE=http://localhost:3000
MGMT_KEY="tp_mgmt_..."

# List / search customers (org-scoped)
curl "$BASE/api/management/customers?q=customer%40example.com" \
  -H "Authorization: Bearer $MGMT_KEY"

# Create customer (always zero balance)
curl "$BASE/api/management/customers" \
  -H "Authorization: Bearer $MGMT_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Acme Customer",
    "email": "customer@example.com",
    "externalId": "cus_123"
  }'

# Top up
curl "$BASE/api/management/customers/$CUSTOMER_ID/balance" \
  -H "Authorization: Bearer $MGMT_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "amountUnits": 5000,
    "currency": "USD",
    "reason": "topup",
    "note": "Prepaid credit"
  }'

# Suspend via PATCH
curl -X PATCH "$BASE/api/management/customers/$CUSTOMER_ID" \
  -H "Authorization: Bearer $MGMT_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "status": "suspended" }'
```

---

# Admin API (`/admin/*`)

The Admin API powers the admin panel and full operator setup. It uses **admin or member JWTs**, not management API keys.

Admin errors always use the standard format (`{ "error": { "code", "message", "details"? } }`, see [Errors](Errors)); the codes listed per route below are `error.code`. When a model provider or catalog source fails, admin responses also include `error.upstream` with the provider's HTTP status and redacted response body for debugging. That detail is never sent on `/v1/*` or `/api/management/*`.

Most write routes require organization role `admin`. Read access varies by route. The active organization is carried by the JWT. Use `POST /admin/organizations/switch` to switch and receive a new JWT.

## Roles and panel permissions

Roles are per organization membership:

- `admin` - holds all panel permissions for the organization.
- `member` - holds an explicit panel-permission allow-list (for example `customers:read`, `balances:write`, `management_keys:write`).

Route gates use panel permissions (`requirePermission`). Admin role passes every permission check. Members need the matching permission.

When a member creates or updates a management API key, they may only grant management scopes for which they hold the corresponding panel permission (`canGrantManagementScopes`). Admins can grant any scope.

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

- `400 validation_error` (`details.issues` per field)
- `409 setup_already_complete`
- `409 username_or_email_taken`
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
- `403 user_disabled`
- `429 too_many_attempts` (with `Retry-After`)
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
- `404 invite_not_found`
- `409 username_or_email_taken`
- `410 invite_expired`
- `429 too_many_attempts` (with `Retry-After`)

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

- `403 forbidden` with `details.reason: "not_owner"`
- `409 last_org`
- `409 org_not_empty` with `details.counts`

`org_not_empty` includes counts:

```json
{
  "error": {
    "code": "org_not_empty",
    "message": "The organization still has data. Remove it before deleting the organization.",
    "details": {
      "counts": {
        "providers": 1,
        "customers": 2,
        "models": 1,
        "plans": 1,
        "apiKeys": 3
      }
    }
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

- `400 validation_error` (unknown `sdkType`)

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

- `400 validation_error` (unknown `sdkType`)
- `502 provider_rejected` / `502 provider_unavailable` / `504 provider_timeout`, with `upstream` detail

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
        "inputUnitsPerMillion": 15,
        "outputUnitsPerMillion": 60
      }
    }
  ]
}
```

Errors:

- `404 not_found`
- `502 provider_unavailable` (catalog source unreachable), with `upstream` detail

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
    "inputUnitsPerMillion": 300,
    "outputUnitsPerMillion": 1200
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
- `metadata` - optional string key/value map, returned on management model reads. Max 50 entries; see [Data Formats](Data-Formats#model-metadata).

Errors:

- `400 validation_error` ("Provider not found", issue path `entries.providerId`)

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
    "inputUnitsPerMillion": 250,
    "outputUnitsPerMillion": 1000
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

- `400 validation_error` ("Model entry not found: …", issue path `entries.id`)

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
    "inputUnitsPerMillion": 300,
    "outputUnitsPerMillion": 1500
  }
}
```

### DELETE /admin/models/:id/entries/:entryId

Requires admin role. Removes one provider entry.

Errors:

- `404 not_found`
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
        "amountUnits": 5000,
        "reservedUnits": 0,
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

Requires `customers:write` (admins have all permissions).

Request:

```json
{
  "externalId": "cus_123",
  "name": "Acme Customer",
  "email": "customer@example.com",
  "metadata": {
    "planSource": "import"
  }
}
```

Customers always start at zero balance. Credit with `POST /admin/customers/:id/balance`. `startingBalance` is rejected.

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
  "amountUnits": 2500,
  "currency": "USD",
  "reason": "topup",
  "note": "Manual prepaid credit"
}
```

Reasons:

- `topup`
- `adjustment`
- `refund`

`amountUnits` can be positive or negative.

Response `201`:

```json
{
  "customer": {},
  "adjustment": {}
}
```

### GET /admin/customers/:id/balance/history

Query parameters:

- `limit` - default 50, max 500.
- `skip` - default 0.

Returns balance adjustments sorted newest first.

### POST /admin/customers/:id/subscription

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
- Customer must not already have an active subscription.

Errors:

- `404 plan_not_found`
- `409 plan_not_active`
- `409 subscription_already_active`

### GET /admin/customers/:id/subscription

Returns active subscription plus plan.

Response:

```json
{
  "subscription": {},
  "plan": {}
}
```

Returns `404 not_found` if no active subscription exists.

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
  "totalCostUnits": 400,
  "totalPriceUnits": 900,
  "currency": "USD",
  "byModel": [
    {
      "modelAliasId": "default-chat",
      "requests": 12,
      "tokens": 25000,
      "costUnits": 400,
      "priceUnits": 900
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
    "amountUnits": 2900,
    "currency": "USD"
  },
  "interval": "month",
  "intervalCount": 1,
  "includedCredit": {
    "amountUnits": 1000,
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
- `limit` - default 50, max 500.
- `skip` - default 0.

Response includes `items` and `total`. Callers without `customers:read` may receive redacted customer linkage on items.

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

- `400 validation_error` (invalid `customerId`)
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

## Management keys

Management API keys (`tp_mgmt_...`) authenticate the server-to-server surface under `/api/management/*` and optional `/v1/*` calls with `chat:write`.

Lifecycle requires `management_keys:read` / `management_keys:write` panel permissions. Admins have both. Members need those permissions, and may only attach scopes they are allowed to grant.

Keys are org-scoped, not customer-scoped. The full secret is returned **once** on create. TokenPanel stores only the prefix and SHA-256 hash.

### GET /admin/management-keys

Lists management keys in the active organization (no secrets).

Query parameters:

- `status` - optional `active` or `revoked`.

Response:

```json
{
  "items": [
    {
      "_id": "66f...",
      "organizationId": "66f...",
      "name": "billing-sync",
      "prefix": "tp_mgmt_abcd1234",
      "scopes": ["customers:read", "customers:write", "balances:write"],
      "status": "active",
      "lastUsedAt": null,
      "createdAt": "2026-01-01T00:00:00.000Z",
      "updatedAt": "2026-01-01T00:00:00.000Z",
      "hasKey": true
    }
  ]
}
```

`keyHash` is never returned. `hasKey` is always `true` when a hash exists.

### POST /admin/management-keys

Creates a management key.

Request:

```json
{
  "name": "billing-sync",
  "scopes": [
    "customers:read",
    "customers:write",
    "balances:read",
    "balances:write",
    "subscriptions:write",
    "plans:read",
    "usage:read",
    "models:read"
  ]
}
```

Fields:

- `name` - required, 1 to 120 chars.
- `scopes` - optional array of scopes. Default `[]` (key authenticates but cannot call gated routes until scopes are granted).

Response `201`:

```json
{
  "managementKey": {
    "_id": "66f...",
    "organizationId": "66f...",
    "name": "billing-sync",
    "prefix": "tp_mgmt_abcd1234",
    "scopes": ["customers:read", "customers:write"],
    "status": "active",
    "lastUsedAt": null,
    "createdAt": "2026-01-01T00:00:00.000Z",
    "updatedAt": "2026-01-01T00:00:00.000Z",
    "hasKey": true
  },
  "key": "tp_mgmt_abcd1234..."
}
```

Store `key` immediately. TokenPanel cannot show the full secret later.

Rare error:

- `500 internal_error` - key generation retries exhausted (extremely unlikely).

### GET /admin/management-keys/:id

Returns one management key without the raw secret.

Errors:

- `404 not_found`

### PATCH /admin/management-keys/:id

Partial update.

Request:

```json
{
  "name": "billing-sync-prod",
  "scopes": ["customers:read", "balances:read"],
  "status": "active"
}
```

Fields (all optional):

- `name`
- `scopes` - full replacement allow-list when provided
- `status` - `active` or `revoked`

### DELETE /admin/management-keys/:id

Soft-revokes the key (`status: "revoked"`). Does not hard-delete, so prefix uniqueness and audit history stay intact.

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

The admin playground route is intentionally not documented as a stable operator API.

Use:

- public `/v1/*` for customer or management-key AI calls
- `/api/management/*` for server-to-server customer lifecycle automation
- `/admin/*` for setup, providers, models, plans, invites, and management-key lifecycle
