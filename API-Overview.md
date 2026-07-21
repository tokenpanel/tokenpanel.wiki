# API Overview

TokenPanel exposes public customer APIs, a scoped server-to-server Management API, and an Admin API for full operator control.

## Base URLs

Production:

```text
https://your-tokenpanel-domain.example
```

Local dev API:

```text
http://localhost:3000
```

OpenAI-compatible SDK base URL:

```text
https://your-tokenpanel-domain.example/v1
```

Anthropic-compatible endpoint root:

```text
https://your-tokenpanel-domain.example/v1
```

## Public customer API

Use customer API keys:

```http
Authorization: Bearer tp_live_your_customer_key
```

Endpoints:

- `GET /v1/models`
- `POST /v1/chat/completions`
- `POST /v1/messages`

Customer API keys authenticate a customer, not an admin user. Public calls are billed to that customer.

## Management API (`/api/management/*`)

Server-to-server automation with management API keys:

```http
Authorization: Bearer tp_mgmt_your_management_key
```

Keys are created by an admin via `POST /admin/management-keys`. Each key has an explicit scope allow-list (`customers:read`, `balances:write`, `chat:write`, and others). There are no wildcard scopes.

Typical uses:

- Create/update customers and change status
- Top up balances and read ledger history
- Lookup customers by email
- List plans and assign subscriptions
- Read usage summaries and model capabilities
- Call `/v1/*` with `chat:write` (optional `customerEmail` attribution)

Full reference: [Management API](Management-API).

## Admin API (`/admin/*`)

Use admin or member JWTs:

```http
Authorization: Bearer <admin_jwt>
```

Admin JWTs come from:

- `POST /admin/auth/signup`
- `POST /admin/auth/login`
- `POST /admin/auth/accept-invite`
- `POST /admin/organizations/switch`

Admin endpoints cover setup and full panel operations (providers, models, plans, invites, customer API keys, management keys). They are not meant to be called by untrusted customer-facing frontends.

## Content type

Requests with JSON bodies should send:

```http
Content-Type: application/json
```

Streaming responses use Server-Sent Events:

```http
Content-Type: text/event-stream
```

## Auth summary

| Surface | Header | Credential | Used by |
| --- | --- | --- | --- |
| Public API | `Authorization: Bearer tp_live_...` | Customer API key | Customer applications |
| Public API (automation) | `Authorization: Bearer tp_mgmt_...` | Management API key + `chat:write` | Server-to-server AI calls |
| Management API | `Authorization: Bearer tp_mgmt_...` | Management API key + scopes | Customer lifecycle automation |
| Admin API | `Authorization: Bearer <jwt>` | Admin/member JWT | Operators and admin panel |

## Public API auth behavior

Invalid, missing, revoked, malformed, or throttled customer or management API keys return:

```http
401 Unauthorized
```

```json
{
  "error": "unauthorized"
}
```

If throttled, response may include `Retry-After`.

Missing or inactive customer (customer-key path) returns:

```http
403 Forbidden
```

```json
{
  "error": "forbidden"
}
```

Management keys on `/v1/*` without required scopes (for example missing `chat:write`) return `403` with a missing-scope style error in the OpenAI or Anthropic error envelope.

## Management API auth behavior (`/api/management/*`)

Missing, invalid, revoked, or customer (`tp_live_`) keys return:

```http
401 Unauthorized
```

```json
{
  "error": "unauthorized"
}
```

Valid management key missing a required scope returns:

```http
403 Forbidden
```

```json
{
  "error": "forbidden",
  "reason": "missing_scope"
}
```

## Admin API auth behavior (`/admin/*`)

Missing or invalid admin JWT returns:

```http
401 Unauthorized
```

```json
{
  "error": "unauthorized"
}
```

Disabled user returns:

```http
403 Forbidden
```

```json
{
  "error": "forbidden",
  "reason": "user_disabled"
}
```

Admin-only endpoints return:

```http
403 Forbidden
```

```json
{
  "error": "forbidden"
}
```

## Organization scoping

**Admin JWTs** are scoped to the user's active organization.

A user can belong to multiple organizations. Role is per organization membership, not global. A user may be admin in one organization and member in another.

Switch organization:

```http
POST /admin/organizations/switch
Authorization: Bearer <admin_jwt>
Content-Type: application/json
```

```json
{
  "organizationId": "66f..."
}
```

Response includes a new JWT scoped to the selected organization.

**Management API keys** are permanently bound to one organization at creation. Org ID always comes from the key, never from the request path or body.

## Model aliases

Customers request TokenPanel model aliases, not upstream model IDs.

Example:

```json
{
  "model": "default-chat",
  "messages": [
    { "role": "user", "content": "Hello" }
  ]
}
```

The operator maps `default-chat` to one or more provider entries, such as:

1. OpenAI-compatible provider, upstream model `gpt-4o-mini`.
2. Anthropic-compatible provider, upstream model `claude-...`.

Fallback is automatic across active entries in ascending priority order.

## Billing summary

Before an upstream call, TokenPanel checks:

- API key model whitelist.
- Model exists and is active.
- Customer balance.
- Rate limits.

After a successful upstream call, TokenPanel writes in one transaction:

- Usage record.
- Customer balance debit.
- Balance adjustment ledger row.
- Rate-limit counter updates.

Streaming calls are settled after stream completion when token usage is known.

## Compatibility boundaries

TokenPanel is API-compatible for common chat-completion and message flows, but it is not a full clone of every upstream provider endpoint.

Supported public endpoints:

- `/v1/models`
- `/v1/chat/completions`
- `/v1/messages`

Not currently documented as supported:

- OpenAI Assistants
- OpenAI Responses API
- Embeddings
- Audio transcription/speech
- Image generation
- Files
- Fine-tuning
- Anthropic batches
- Anthropic files

## Health check

```http
GET /health
```

When MongoDB is reachable:

```json
{
  "status": "ok"
}
```

When MongoDB is unreachable:

```http
503
```

```json
{
  "status": "unavailable"
}
```
