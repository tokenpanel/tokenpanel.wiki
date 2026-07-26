# Data Formats

This page defines common shapes used across public and management APIs.

## IDs

Stored MongoDB object IDs are returned as strings in API JSON where possible.

Examples:

```json
"66f4c0cf0c2a8e1a2b908777"
```

Some management responses may include Mongo-shaped values depending on route. Treat IDs as opaque strings.

## Dates

Dates are ISO 8601 strings in JSON responses unless returned from a raw Mongo shape.

Example:

```json
"2026-01-01T00:00:00.000Z"
```

Date query parameters should use ISO 8601 strings:

```text
from=2026-01-01T00%3A00%3A00.000Z
to=2026-02-01T00%3A00%3A00.000Z
```

## Money

Money uses integer units plus ISO currency code. No floats.

Field name is `amountUnits` (not a legacy `amountMinor` alias on the wire).

Scale follows the ISO 4217 exponent for the currency (USD: 1 unit = $0.01; JPY: 1 unit = ¥1).

```json
{
  "amountUnits": 2500,
  "currency": "USD"
}
```

Customer balance documents also include holds:

```json
{
  "amountUnits": 5000,
  "reservedUnits": 0,
  "currency": "USD"
}
```

- `amountUnits` - prepaid balance.
- `reservedUnits` - units held for in-flight generation (released on cancel/settlement).
- Available to spend is effectively `amountUnits - reservedUnits` (floored at 0).

Examples:

- USD 25.00 -> `2500`
- USD 0.01 -> `1`
- JPY 500 -> `500`

Currency codes must be uppercase ISO 4217 strings like `USD`.

## Token price schedule

Model pricing uses integer currency units per 1,000,000 tokens.

```json
{
  "inputUnitsPerMillion": 300,
  "outputUnitsPerMillion": 1200,
  "reasoningUnitsPerMillion": 1200,
  "cacheReadUnitsPerMillion": 30,
  "cacheWriteUnitsPerMillion": 300,
  "inputAudioUnitsPerMillion": 1000,
  "outputAudioUnitsPerMillion": 2000
}
```

Example:

- `$3.00 / 1M input tokens` -> `inputUnitsPerMillion: 300`
- `$12.00 / 1M output tokens` -> `outputUnitsPerMillion: 1200`

Required:

- `inputUnitsPerMillion`
- `outputUnitsPerMillion`

Optional:

- `reasoningUnitsPerMillion`
- `cacheReadUnitsPerMillion`
- `cacheWriteUnitsPerMillion`
- `inputAudioUnitsPerMillion`
- `outputAudioUnitsPerMillion`

## Model limits

```json
{
  "context": 128000,
  "input": 128000,
  "output": 4096
}
```

Required:

- `context`

Optional:

- `input`
- `output`

`output` is used as the preflight completion cap when a public OpenAI-compatible request omits `max_tokens` or `max_completion_tokens`. If neither request nor model supplies an output cap, TokenPanel uses a default cap of 4096 for preflight estimation.

## Modalities

```json
{
  "input": ["text", "image"],
  "output": ["text"]
}
```

Allowed values:

- `text`
- `image`
- `audio`
- `video`
- `pdf`

## Model capabilities

```json
{
  "reasoning": true,
  "toolCall": true,
  "structuredOutput": true,
  "temperature": true,
  "attachment": false
}
```

Fields:

- `reasoning` - model supports reasoning or thinking mode.
- `toolCall` - model supports tool/function calling.
- `structuredOutput` - model supports structured responses.
- `temperature` - model accepts temperature control.
- `attachment` - model supports attachments or non-text input.

## Model metadata

Operators attach a string key/value map to a model via admin `POST`/`PATCH /admin/models`. It is returned as `metadata` on the management model reads (`/api/management/models`, `/api/management/models/active`, `/api/management/models/:id`) so management-key consumers can surface product information (e.g. `intelligence`, `modelCost`).

```json
{
  "metadata": {
    "intelligence": "high",
    "modelCost": "tier-2"
  }
}
```

Constraints:

- Values must be strings, max 2000 characters each.
- Max 50 entries.
- Keys are 1-80 characters after trim, no control characters, no leading `$`.
- Reserved keys rejected: `__proto__`, `prototype`, `constructor`.
- Defaults to `{}` when unset.

The public OpenAI-compatible `GET /v1/models` does **not** include metadata; it returns the fixed OpenAI model object shape only.

## Model status

Allowed values:

- `alpha`
- `beta`
- `deprecated`
- `ga`

## Rate-limit rule

```json
{
  "id": "daily-token-cap",
  "windowSeconds": 86400,
  "dimension": "tokens",
  "capValue": 1000000,
  "scope": "customer",
  "scopeTarget": null,
  "currency": null,
  "active": true
}
```

Fields:

- `id` - stable rule ID. Optional on create; generated if omitted.
- `windowSeconds` - rolling window length in seconds. Max 31536000.
- `dimension` - `tokens`, `requests`, or `spend_units` (spend is in currency integer units).
- `capValue` - positive cap in the selected dimension.
- `scope` - `customer`, `plan`, `model`, or `endpoint`.
- `scopeTarget` - model alias or endpoint path for scoped rules.
- `currency` - required by convention for spend limits.
- `active` - inactive rules are ignored.

Common windows:

- 1 hour: `3600`
- 5 hours: `18000`
- 1 day: `86400`
- 1 week: `604800`
- 30 days: `2592000`

## Customer statuses

Allowed values:

- `active`
- `suspended`
- `closed`

Only `active` customers can use public API keys.

## API key statuses

Customer API keys (`tp_live_...`) and management API keys (`tp_mgmt_...`) share the same status values:

- `active`
- `revoked`

Only `active` keys can authenticate. Customer keys call `/v1/*`. Management keys call `/api/management/*` and, with scopes, may call `/v1/*`.

## Management scopes

Management API keys carry an explicit allow-list. Allowed values:

- `models:read`
- `customers:read`
- `customers:write`
- `balances:read`
- `balances:write`
- `usage:read`
- `plans:read`
- `subscriptions:write`
- `chat:write`

There are no wildcards. An empty `scopes` array authenticates but cannot access gated routes.

## User roles

Allowed values:

- `admin`
- `member`

Role is attached to the user's membership in the active organization. Members may also carry fine-grained panel permissions; admins are treated as holding all panel permissions.

## Provider SDK types

Allowed built-in values:

- `openai-compatible`
- `anthropic-compatible`

Future plugin values follow:

```text
plugin:<id>
```

Example:

```text
plugin:my-provider
```
