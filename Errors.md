# Errors

TokenPanel has different error shapes for public OpenAI-compatible routes, public Anthropic-compatible routes, simple auth middleware failures, Management API routes (`/api/management/*`), and Admin API routes (`/admin/*`).

## Public auth errors

Auth middleware runs before OpenAI/Anthropic route formatting. It accepts both `tp_live_` customer keys and `tp_mgmt_` management keys.

Missing, malformed, revoked, invalid, or throttled API key:

```http
401 Unauthorized
```

```json
{
  "error": "unauthorized"
}
```

If throttled, response may include:

```http
Retry-After: 60
```

Missing or inactive customer (customer-key path):

```http
403 Forbidden
```

```json
{
  "error": "forbidden"
}
```

Management key missing required scope on a public route (for example `chat:write` for chat, or `models:read`/`chat:write` for model list) returns `403` inside the OpenAI or Anthropic error envelope with a missing-scope style message.

## OpenAI-compatible errors

Routes:

- `GET /v1/models`
- `POST /v1/chat/completions`

Shape:

```json
{
  "error": {
    "message": "error message",
    "type": "invalid_request_error",
    "code": "error_code"
  }
}
```

Type mapping:

- `rate_limited` -> `rate_limit_error`
- `insufficient_balance` -> `billing_error`
- all other route/billing codes -> `invalid_request_error`

Examples:

Invalid body:

```http
400 Bad Request
```

```json
{
  "error": {
    "message": "messages: Array must contain at least 1 element(s)",
    "type": "invalid_request_error",
    "code": "invalid_request"
  }
}
```

Model not found:

```http
404 Not Found
```

```json
{
  "error": {
    "message": "Model 'missing-model' not found or inactive",
    "type": "invalid_request_error",
    "code": "model_not_found"
  }
}
```

Upstream failure:

```http
502 Bad Gateway
```

```json
{
  "error": {
    "message": "All providers failed",
    "type": "invalid_request_error",
    "code": "all_providers_failed"
  }
}
```

## Anthropic-compatible errors

Route:

- `POST /v1/messages`

Shape:

```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "error message"
  }
}
```

Type mapping:

- `rate_limited` -> `rate_limit_error`
- `insufficient_balance` -> `billing_error`
- all other route/billing codes -> `invalid_request_error`

Example:

```http
400 Bad Request
```

```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "max_tokens: Required"
  }
}
```

## Management API errors (`/api/management/*`)

Management routes generally return simple JSON:

```json
{
  "error": "not_found"
}
```

Auth failures (including customer keys used on management routes):

```http
401 Unauthorized
```

```json
{
  "error": "unauthorized"
}
```

Missing scope:

```http
403 Forbidden
```

```json
{
  "error": "forbidden",
  "reason": "missing_scope"
}
```

When a non-zero opening balance is requested without `balances:write`, the response may also include `"scope": "balances:write"`.

Common conflict/error codes:

| Code | Status | When |
| --- | --- | --- |
| `duplicate_external_id_or_email` | 409 | Customer create/update collision in org |
| `currency_mismatch` | 409 | Balance write currency differs from non-zero wallet |
| `plan_not_found` | 404 | Subscribe with unknown plan |
| `plan_not_active` | 409 | Subscribe to inactive plan |
| `subscription_already_active` | 409 | Customer already has active subscription |
| `insert_failed` | 500 | Unexpected insert failure |

`currency_mismatch` includes:

```json
{
  "error": "currency_mismatch",
  "balanceCurrency": "USD",
  "requestCurrency": "EUR"
}
```

Validation failures typically return `400` from the route validator.

## Admin API errors (`/admin/*`)

Admin routes generally return simple JSON:

```json
{
  "error": "not_found"
}
```

Some routes include more details:

```json
{
  "error": "validation_error",
  "details": {
    "password": ["String must contain at least 8 character(s)"]
  }
}
```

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

Management key creation may return:

```json
{
  "error": "prefix_collision"
}
```

with status `503` if generation retries are exhausted (extremely rare).

Validation may return `400` or `422` depending on route-specific validation handler.

## Common status codes

### 400 Bad Request

Request body, query parameter, or ID format is invalid.

Examples:

- invalid JSON
- invalid ObjectId
- invalid customer ID
- entry ID not found in fallback reorder
- provider not found while creating model entry

### 401 Unauthorized

Authentication failed.

Examples:

- missing bearer token
- invalid admin JWT
- invalid customer API key (`tp_live_`)
- invalid management API key (`tp_mgmt_`)
- revoked customer or management API key
- customer key used on `/api/management/*`
- invite password mismatch for existing user

### 402 Payment Required

Billing preflight failed.

Examples:

- insufficient customer balance
- balance currency does not match model currency

### 403 Forbidden

Authenticated but not allowed.

Examples:

- customer inactive
- API key model whitelist blocks requested model
- management key missing required scope
- admin route requires `admin` role
- user is not member of organization
- user is not owner of organization being deleted

### 404 Not Found

Resource not found, inactive, or not in active organization.

Examples:

- model alias not active
- provider ID not found
- customer ID not found
- invite token invalid

### 409 Conflict

Request conflicts with existing state.

Examples:

- first-run setup already complete
- username/email already taken
- duplicate customer external ID/email
- provider is in use by models
- deleting last model entry
- organization not empty
- customer already has active subscription
- management balance currency mismatch
- management plan not active

### 410 Gone

Invite token expired.

### 422 Unprocessable Entity

Some validation errors or unknown SDK type.

Examples:

- `unknown_sdk_type`
- route-specific zod validation errors

### 429 Too Many Requests

Throttle or rate limit.

Examples:

- login brute-force throttle
- invite-token guessing throttle
- API key prefix brute-force throttle
- customer token/request/spend limit exceeded

### 500 Internal Server Error

Server misconfiguration or internal failure.

Examples:

- `JWT_SECRET` missing
- unexpected insert failure

### 502 Bad Gateway

Upstream provider or adapter failed.

Examples:

- provider inactive or missing
- no adapter for provider SDK type
- upstream model/list call failed
- all provider entries failed

### 503 Service Unavailable

No active provider entries for requested model.

Also used for extremely rare management-key `prefix_collision` on create.

## Retry guidance

Retry only when:

- status is `429` and `Retry-After` has elapsed.
- status is `502` and failure appears transient.
- status is `503` after operator fixes model entries.

Do not retry without changes when:

- status is `400`
- status is `401`
- status is `402`
- status is `403`
- status is `404`
- status is `409`
- status is `410`
- status is `422`

For streaming responses, upstream errors may appear as SSE error payloads before the stream closes.
