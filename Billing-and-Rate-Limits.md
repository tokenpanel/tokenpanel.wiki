# Billing and Rate Limits

TokenPanel uses prepaid customer balances, append-only usage records, append-only balance adjustments, and rolling rate-limit counters.

## Billing model

Each public AI request belongs to:

- Organization
- Customer
- Customer API key
- TokenPanel model alias
- Provider entry that served the request
- Upstream provider model

TokenPanel tracks:

- Cost - what the organization pays upstream.
- Price - what the customer is charged.
- Margin - difference between price and cost.

Money is always stored as integer units.

## Price schedule

Model and entry pricing use integer units per 1,000,000 tokens:

```json
{
  "inputUnitsPerMillion": 300,
  "outputUnitsPerMillion": 1200,
  "reasoningUnitsPerMillion": 1200,
  "cacheReadUnitsPerMillion": 30,
  "cacheWriteUnitsPerMillion": 300
}
```

Example in USD:

- `300` = `$3.00 / 1M tokens`
- `1200` = `$12.00 / 1M tokens`

## Charge calculation

Customer price uses:

```text
entry.price if present, otherwise model.price
```

Organization cost uses:

```text
entry.cost if present, otherwise 0
```

TokenPanel rounds each token bucket up independently:

```text
ceil(tokens * minorPerMillion / 1,000,000)
```

Buckets:

- prompt/input tokens
- completion/output tokens
- reasoning tokens
- cache read tokens
- cache write tokens

If an optional bucket price is omitted, that bucket contributes `0`.

## Request preflight

Before calling upstream, TokenPanel checks:

1. API key is valid and active.
2. Customer exists and is active.
3. Requested model alias exists and is active.
4. API key whitelist allows the model alias.
5. Estimated spend fits customer balance.
6. Estimated usage fits active rate-limit rules.

Preflight happens before any paid upstream call.

## Token estimate

Preflight uses conservative estimates:

- Text prompt: `ceil(character_count / 4)`, minimum `1`.
- Each non-text content part adds fixed overhead.
- Completion cap:
  - OpenAI-compatible: `max_tokens`, else `max_completion_tokens`, else model `limits.output`, else `4096`.
  - Anthropic-compatible: request `max_tokens`.

This can reject marginal requests before the upstream provider is called. That is intentional because underestimating would allow customers to exceed balance or limits.

## Fallback price estimate

Models can have multiple active provider entries. A lower priority number is tried first.

For preflight spend checks, TokenPanel uses the worst-case active entry price:

```text
max price across active entries
```

Reason: if primary provider fails and fallback provider is more expensive, preflight must still reserve enough balance.

Settlement uses the actual entry that served the request.

## Settlement

Before calling upstream, TokenPanel may **reserve** estimated spend on the customer balance (`reservedUnits`). After a successful upstream response, TokenPanel settles in one MongoDB transaction:

- Usage record.
- Customer balance debit (and release of the reservation).
- Balance adjustment ledger row with reason `usage_debit`.
- Rate-limit counter updates.

If the client disconnects before commit, the reservation is released without billing.

If settlement fails after upstream success, TokenPanel logs the failure for reconciliation. For non-streaming calls, settlement failure does not convert an already-successful upstream response into a 502. For streaming calls, settlement runs after the stream closes.

## Usage record

Usage records are append-only and include:

- customer ID
- API key ID
- model alias
- provider ID
- upstream model ID
- protocol: `openai` or `anthropic`
- prompt tokens
- completion tokens
- reasoning tokens
- cache read/write tokens
- total tokens
- cost units (`costUnits`)
- price units (`priceUnits`)
- currency
- upstream request ID when available
- HTTP status
- duration
- occurrence timestamp

## Balance adjustments

Balance adjustments are append-only ledger rows.

Reasons:

- `topup`
- `usage_debit`
- `refund`
- `adjustment`
- `overage`

Manual balance API supports:

- `topup`
- `adjustment`
- `refund`

Usage settlement creates:

- `usage_debit`

## Balance behavior

Customer balance shape:

```json
{
  "amountUnits": 5000,
  "reservedUnits": 0,
  "currency": "USD"
}
```

- `amountUnits` - prepaid balance ledger total.
- `reservedUnits` - hold for in-flight generation. Released on successful settlement or cancel/abort before commit.
- Available balance for preflight is `amountUnits - reservedUnits` (floored at 0).

Balance checks require customer balance currency to match model currency.

If balance is too low, OpenAI-compatible routes return `429` (OpenAI has no `402`; this matches an OpenAI account out of quota) and `/v1/messages` returns `402 billing_error`. SDKs do not retry either (`x-should-retry: false`).

OpenAI-compatible error:

```http
429 Too Many Requests
x-should-retry: false
```

```json
{
  "error": {
    "message": "Insufficient balance to complete the request.",
    "type": "insufficient_quota",
    "param": null,
    "code": "insufficient_quota",
    "details": {
      "balanceMicros": 100000,
      "requiredMicros": 250000,
      "currency": "USD"
    }
  }
}
```

If currency differs (`400` on OpenAI-compatible routes, `402` on `/v1/messages`):

```json
{
  "error": {
    "message": "The customer's balance currency does not match the model's currency.",
    "type": "invalid_request_error",
    "param": null,
    "code": "currency_mismatch",
    "details": {
      "balanceCurrency": "EUR",
      "modelCurrency": "USD"
    }
  }
}
```

## Rate-limit rules

Rate limit rule:

```json
{
  "id": "daily-spend",
  "windowSeconds": 86400,
  "dimension": "spend_units",
  "capValue": 5000,
  "scope": "customer",
  "scopeTarget": null,
  "currency": "USD",
  "active": true
}
```

Dimensions:

- `tokens` - total tokens.
- `requests` - request count.
- `spend_units` - customer price charged, in currency integer units.

Scopes:

- `customer` - applies to all usage by customer.
- `plan` - applies to all subscribers of the plan rule source.
- `model` - applies to one model alias.
- `endpoint` - applies to one endpoint path or target.

Windows are arbitrary seconds.

Common values:

- `3600` - 1 hour
- `18000` - 5 hours
- `86400` - 1 day
- `604800` - 1 week
- `2592000` - 30 days

## Effective rules

TokenPanel builds effective rules from:

- Active customer's active subscription plan rate limits.
- Customer-specific override rules stored in customer limits.

Rules are merged by `id`; customer override wins for the same ID.

Plan rate limits are configured through the Admin API (`/admin/plans`). Customer-limit override storage exists in the backend schema, but no stable operator endpoint is documented here for direct customer-limit management.

### Management-key `/v1` billing

When a management key (`tp_mgmt_...`) calls `/v1/chat/completions` or `/v1/messages`:

- **With `customerEmail`** resolved to an active customer in the key's org: full preflight (balance + rate limits) and settlement debit that customer.
- **Without `customerEmail`**: usage may still be recorded for audit; no customer balance debit and no rate-limit counter updates.

## 429 response

OpenAI-compatible:

```http
429 Too Many Requests
Retry-After: 60
x-should-retry: true
```

```json
{
  "error": {
    "message": "Rate limit exceeded. Retry after the time given in Retry-After.",
    "type": "rate_limit_error",
    "param": null,
    "code": "rate_limit_exceeded",
    "details": {
      "retryAfterSeconds": 60,
      "dimension": "tokens",
      "cap": 100000,
      "current": 99000,
      "windowSeconds": 86400
    }
  }
}
```

Anthropic-compatible:

```http
429 Too Many Requests
Retry-After: 60
x-should-retry: true
```

```json
{
  "type": "error",
  "error": {
    "type": "rate_limit_error",
    "code": "rate_limited",
    "message": "Rate limit exceeded. Retry after the time given in Retry-After.",
    "details": {
      "retryAfterSeconds": 60,
      "dimension": "tokens",
      "cap": 100000,
      "current": 99000,
      "windowSeconds": 86400
    }
  }
}
```

## Plans and subscriptions

Plans store:

- recurring price
- interval
- included credit
- included tokens
- rate-limit rules
- active status

Subscriptions connect customers to plans and define a current period.

Important: public API billing debits the customer balance on successful usage. Plan `includedCredit` and `includedTokens` are stored as plan metadata/allowances; make sure your operator flow credits balances or configures rate limits according to your business model.

## Model whitelist

API keys can restrict model access:

```json
{
  "modelWhitelist": ["default-chat", "cheap-chat"]
}
```

Empty array means all active organization models.

If a customer requests a model outside the whitelist:

```http
403 Forbidden
```

```json
{
  "error": {
    "message": "Your API key does not allow model 'expensive-chat'",
    "type": "invalid_request_error",
    "code": "model_not_allowed"
  }
}
```
