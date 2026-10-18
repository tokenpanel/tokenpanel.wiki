# Errors

TokenPanel has one **standard** for errors: every failure has a stable `code`, one HTTP status per code, and a message written by TokenPanel. Responses from upstream model providers are never forwarded to your applications.

| Surface | Paths | Error format |
| --- | --- | --- |
| OpenAI-compatible | `/v1/models`, `/v1/chat/completions` | Standard, in OpenAI's error format. No versioning. |
| Anthropic-compatible | `/v1/messages` | Standard, in Anthropic's error format. No versioning. |
| Management API | `/api/management/*` | Version 1 (legacy) by default; standard with `TokenPanel-Version: 2` |
| Admin API | `/admin/*` | Standard, plus upstream debugging detail |

## OpenAI- and Anthropic-compatible routes (`/v1/*`)

These routes follow the providers' published error contracts, so the official SDKs, and tools built on them, raise the right exception, retry only what can succeed, and show TokenPanel's message. There is no TokenPanel header to send; `TokenPanel-Version` is ignored here.

### OpenAI format

```http
HTTP/1.1 404 Not Found
x-should-retry: false
```

```json
{
  "error": {
    "message": "Model 'default-chat' not found or inactive",
    "type": "invalid_request_error",
    "param": null,
    "code": "model_not_found"
  }
}
```

| Field | Value |
| --- | --- |
| `message` | TokenPanel's message, safe to show to end users |
| `type` | `invalid_request_error` for 4xx, `rate_limit_error` or `insufficient_quota` for 429, `service_unavailable_error` for 503, `server_error` for other 5xx |
| `param` | First invalid request field for validation errors, otherwise `null` |
| `code` | OpenAI's code where one exists (`invalid_api_key`, `model_not_found`, `rate_limit_exceeded`, `insufficient_quota`), otherwise the [TokenPanel code](#error-codes) |
| `details` | Optional extra context (validation `issues`, rate-limit numbers, balances). Ignored by SDKs. |

The OpenAI SDKs raise `BadRequestError` (400), `AuthenticationError` (401), `PermissionDeniedError` (403), `NotFoundError` (404), `RateLimitError` (429) and `InternalServerError` (5xx). OpenAI has no `402`: a customer out of balance gets `429` with `type` and `code` `insufficient_quota`, like an OpenAI account out of quota.

### Anthropic format

```json
{
  "type": "error",
  "error": {
    "type": "not_found_error",
    "code": "model_not_found",
    "message": "Model 'default-chat' not found or inactive"
  }
}
```

`error.type` follows Anthropic's documented status table: `400` `invalid_request_error`, `401` `authentication_error`, `402` `billing_error`, `403` `permission_error`, `404` `not_found_error`, `409` `conflict_error`, `413` `request_too_large`, `429` `rate_limit_error`, `504` `timeout_error`, other `5xx` `api_error`. `code` (TokenPanel's code) and `details` are extra fields; Anthropic's API allows its error objects to grow, so SDKs ignore them.

### Retries

Every error carries `x-should-retry: true` or `false`. The OpenAI and Anthropic SDKs obey this header before their default rules (which would retry every 409, 429 and 5xx), so they retry rate limits and temporary provider outages but not a provider rejection or an exhausted balance. `429` responses also carry `Retry-After` (seconds).

### Streaming

Once a stream has started the HTTP status is already `200`; a failure is the last event:

- OpenAI: `data: {"error":{"message":…,"type":…,"param":…,"code":…}}`. The OpenAI SDKs raise `APIError` for it.
- Anthropic: `event: error` then `data: {"type":"error","error":{…}}`, the same shape as Anthropic's own mid-stream errors.

`stream_interrupted` means the upstream stream ended early and the output may be incomplete.

### Changes for existing `/v1` integrations

The `/v1` routes changed in place in October 2026 to follow these contracts. Applications that only use an SDK's exception classes keep working. Code that checks exact values should note:

| Before | Now |
| --- | --- |
| Auth failure body `{"error":"unauthorized"}` | `401` in the OpenAI/Anthropic format, OpenAI `code: invalid_api_key` |
| Inactive customer `{"error":"forbidden"}` | `403` `customer_inactive` |
| Provider rejection with the provider's own status, `code: upstream_error` | `502` `provider_rejected`, not retried |
| Streamed provider failure `code: upstream_error` | The specific provider code |
| OpenAI `invalid_request` | `validation_error` with `param` |
| OpenAI `402 insufficient_balance` | `429 insufficient_quota` |
| OpenAI `402 currency_mismatch` | `400 currency_mismatch` |
| OpenAI `rate_limited` with `dimension`, `cap`, … at the top level | `rate_limit_exceeded`, numbers under `details` |
| `no_active_entries` / `adapter_missing` | `no_active_providers` / `provider_not_supported` |
| `stream_truncated` | `stream_interrupted` |

## Management API versions

The Management API keeps its original (version 1) error responses so live integrations never break. Send `TokenPanel-Version: 2` to use the standard:

```bash
curl https://your-tokenpanel-domain.example/api/management/customers \
  -H "Authorization: Bearer tp_mgmt_your_management_key" \
  -H "TokenPanel-Version: 2"
```

| Header | Behavior |
| --- | --- |
| absent or `1` | [Version 1 errors](#management-api-version-1-reference), unchanged |
| `2` | Standard errors |
| anything else | `400 unsupported_api_version` |

The response echoes the version in effect in `TokenPanel-Version` (readable from browsers). Only error responses differ between versions; successful responses are identical.

## Standard format (Management API v2, Admin API)

```json
{
  "error": {
    "code": "plan_not_active",
    "message": "The selected plan is not active."
  }
}
```

| Field | Meaning |
| --- | --- |
| `code` | Stable machine-readable code from the [code table](#error-codes). Branch on this. |
| `message` | Human-readable sentence written by TokenPanel. Safe to show to end users. |
| `details` | Optional structured context: validation `issues`, rate-limit numbers, balance amounts, required `scope`, counts. |
| `upstream` | Admin API only. See [Upstream provider errors](#upstream-provider-errors). |

Validation failures are always `400 validation_error`. The message names the problem and `details.issues` lists the issues found, each with a dot-joined `path` (validation currently stops at the first issue):

```json
{
  "error": {
    "code": "validation_error",
    "message": "Invalid request: name: is missing",
    "details": {
      "issues": [{ "path": "name", "message": "is missing" }]
    }
  }
}
```

`429` responses include `Retry-After`; `rate_limited` reports the limit in `details` (`retryAfterSeconds`, `dimension`, `cap`, `current`, `windowSeconds`). Standard errors on every surface carry `x-should-retry`.

## Error codes

One code, one status. The message shown is the default; codes marked *curated* may carry a more specific TokenPanel-written message (for example `not_found` → "Customer not found").

On the OpenAI-compatible routes, which have no `402`, two billing codes use OpenAI's statuses instead: `insufficient_balance` is `429` (`code: insufficient_quota`) and `currency_mismatch` is `400`. OpenAI-compatible responses also use OpenAI's own `code` for `unauthorized` (`invalid_api_key`) and `rate_limited` (`rate_limit_exceeded`).

### Request

| Code | Status | Default message |
| --- | --- | --- |
| `validation_error` | 400 | The request is invalid. *(curated; see `details.issues`)* |
| `unsupported_api_version` | 400 | Unsupported TokenPanel-Version header. Supported versions: 1, 2. |
| `invalid_idempotency_key` | 400 | Idempotency-Key must be between 1 and 128 characters. |
| `payload_too_large` | 413 | The request body is too large. |

### Authentication and permissions

| Code | Status | Default message |
| --- | --- | --- |
| `unauthorized` | 401 | Missing or invalid credentials. |
| `invalid_credentials` | 401 | Invalid username or password. *(curated)* |
| `forbidden` | 403 | You do not have permission to perform this action. *(curated; `details.reason` when known)* |
| `missing_scope` | 403 | The API key is missing a required scope. *(`details.scope` or `details.requiredScopes`)* |
| `user_disabled` | 403 | This user account is disabled. |
| `customer_inactive` | 403 | The customer account is not active. |
| `model_not_allowed` | 403 | This API key is not allowed to use the requested model. *(curated)* |

### Resources

| Code | Status | Default message |
| --- | --- | --- |
| `not_found` | 404 | The requested resource was not found. *(curated)* |
| `model_not_found` | 404 | The requested model does not exist or is not active. *(curated)* |
| `customer_not_found` | 404 | Customer not found. |
| `plan_not_found` | 404 | Plan not found. |
| `invite_not_found` | 404 | The invite link is invalid or has expired. |
| `invite_expired` | 410 | This invite has expired. |

### Conflicts

| Code | Status | Default message |
| --- | --- | --- |
| `conflict` | 409 | The request conflicts with the current state of the resource. |
| `invalid_state` | 409 | The resource is not in a state that allows this action. *(curated)* |
| `duplicate_external_id_or_email` | 409 | A customer with this external ID or email already exists. |
| `email_taken` | 409 | This email address is already in use. |
| `username_or_email_taken` | 409 | This username or email address is already in use. |
| `slug_taken` | 409 | This organization slug is already taken. |
| `setup_already_complete` | 409 | First-run setup has already been completed. |
| `organization_creation_failed` | 409 | The organization could not be created. Try again. |
| `last_org` | 409 | You cannot delete your only organization. |
| `org_not_empty` | 409 | The organization still has data. Remove it before deleting the organization. *(`details.counts`)* |
| `provider_in_use` | 409 | The provider is still used by one or more models. *(curated)* |
| `last_entry` | 409 | A model must keep at least one provider entry. |
| `plan_not_active` | 409 | The selected plan is not active. |
| `subscription_already_active` | 409 | The customer already has an active subscription. |
| `idempotency_key_reused` | 409 | This Idempotency-Key was already used for a different balance adjustment. |

### Billing and limits

| Code | Status | Default message |
| --- | --- | --- |
| `insufficient_balance` | 402 | Insufficient balance to complete the request. *(`details` balance/required micros)* |
| `currency_mismatch` | 402 | The customer's balance currency does not match the model's currency. |
| `rate_limited` | 429 | Rate limit exceeded. Retry after the time given in Retry-After. |
| `budget_exceeded` | 429 | Budget exceeded. |
| `too_many_attempts` | 429 | Too many attempts. Try again after the time given in Retry-After. |

### Model providers

| Code | Status | Default message |
| --- | --- | --- |
| `provider_rejected` | 502 | The model provider rejected the request. |
| `provider_unavailable` | 502 | The model provider is unavailable. Try again later. |
| `all_providers_failed` | 502 | All providers for this model failed. Try again later. |
| `provider_protocol` | 502 | The model provider returned an invalid response. |
| `provider_not_supported` | 502 | The model's provider type is not supported by this server. |
| `no_active_providers` | 503 | This model has no active providers. |
| `provider_timeout` | 504 | The model provider did not respond in time. |
| `stream_interrupted` | 502 (stream event) | The response stream ended before it completed; the output may be incomplete. |

### Server

| Code | Status | Default message |
| --- | --- | --- |
| `service_unavailable` | 503 | The service is temporarily unavailable. Try again later. |
| `server_misconfigured` | 500 | The server is misconfigured. Contact the operator. |
| `internal_error` | 500 | An internal error occurred. |

Most error responses also carry `x-request-id` and `x-trace-id` headers. Quote them when reporting a problem to the operator.

## Upstream provider errors

When a model provider fails, applications only see one of the provider codes above, with TokenPanel's message and status. The provider's status code, response body and adapter details are never included on `/v1/*` or the Management API.

The operator can still debug: Admin API responses (including the admin playground) add an `upstream` object with the provider's HTTP status and its response body (secrets redacted, at most 500 characters), and use the specific internal message:

```json
{
  "error": {
    "code": "provider_rejected",
    "message": "openai chatComplete failed (HTTP 400)",
    "upstream": {
      "status": 400,
      "detail": "{\"error\":{\"message\":\"Model z-ai/glm-5.3 does not exist\"}}"
    }
  }
}
```

## Retry guidance

Prefer the `x-should-retry` header. In short, retry with backoff only for:

- `429 rate_limited` / `too_many_attempts`, after `Retry-After`.
- `502 provider_unavailable`, `502 all_providers_failed`, `504 provider_timeout`, `503 service_unavailable`, `500 internal_error`.

Do not retry unchanged requests for other codes (fix the request, balance, model, or provider configuration first).

## Management API version 1 reference

Version 1 is frozen: these shapes, statuses and codes do not change.

Auth failures (missing, invalid, revoked, throttled key, or a customer `tp_live_` key) return `401` `{ "error": "unauthorized" }`, with `Retry-After` when throttled. A key missing a scope returns `403` `{ "error": "forbidden", "reason": "missing_scope" }`.

### Error bodies

Simple JSON with the code in `error`:

```json
{ "error": "not_found" }
```

Missing scope: `403` `{ "error": "forbidden", "reason": "missing_scope" }` (may include `"scope": "balances:write"`). Validation failures return `400` with the ParseError body.

| Code | Status | When |
| --- | --- | --- |
| `duplicate_external_id_or_email` | 409 | Customer create/update collision in org |
| `idempotency_key_reused` | 409 | Idempotency-Key replayed with a different balance operation |
| `invalid_idempotency_key` | 400 | Idempotency-Key blank or longer than 128 chars |
| `plan_not_found` | 404 | Subscribe with unknown plan |
| `plan_not_active` | 409 | Subscribe to inactive plan |
| `subscription_already_active` | 409 | Customer already has active subscription |
| `currency_mismatch` | 409 | Balance adjustment currency differs from the customer's balance currency |
