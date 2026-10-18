# OpenAI-Compatible API

TokenPanel exposes an OpenAI-compatible chat API for customer applications.

Base URL for OpenAI SDKs:

```text
https://your-tokenpanel-domain.example/v1
```

Local dev:

```text
http://localhost:3000/v1
```

Auth (customer applications):

```http
Authorization: Bearer tp_live_your_customer_key
```

Auth (server-to-server automation):

```http
Authorization: Bearer tp_mgmt_your_management_key
```

Management keys need `chat:write` for chat completions and `models:read` or `chat:write` for model list. See [Management API](Management-API#management-keys-on-public-v1).

## Supported endpoints

- `GET /v1/models`
- `POST /v1/chat/completions`

Other OpenAI endpoints are not currently part of the supported public API.

## SDK example

```ts
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: "tp_live_your_customer_key",
  baseURL: "https://your-tokenpanel-domain.example/v1",
});

const response = await client.chat.completions.create({
  model: "default-chat",
  messages: [
    { role: "user", content: "Write a short welcome email." },
  ],
});

console.log(response.choices[0]?.message.content);
```

## GET /v1/models

Lists active model aliases available to the authenticated principal.

- **Customer key (`tp_live_`)**: if the key has a model whitelist, only whitelisted aliases are returned. Empty whitelist means all active organization models.
- **Management key (`tp_mgmt_`)**: requires `models:read` or `chat:write`. No per-key whitelist; all active organization models are returned.

### Request

```http
GET /v1/models
Authorization: Bearer tp_live_your_customer_key
```

### Response

```json
{
  "object": "list",
  "data": [
    {
      "id": "default-chat",
      "object": "model",
      "created": 1767225600,
      "owned_by": "tokenpanel"
    }
  ]
}
```

Fields:

- `id` - TokenPanel model alias. Use this as `model` in chat requests.
- `object` - always `model`.
- `created` - Unix timestamp from TokenPanel model creation time.
- `owned_by` - always `tokenpanel`.

### Errors

- `401 invalid_api_key` - missing, invalid, revoked, or throttled API key.
- `403 customer_inactive` (customer keys) or `403 missing_scope` (management keys).

## POST /v1/chat/completions

Creates a chat completion through the configured TokenPanel model alias. TokenPanel routes the call to the first active provider entry in priority order and falls back to later entries if upstream calls fail.

### Request

```http
POST /v1/chat/completions
Authorization: Bearer tp_live_your_customer_key
Content-Type: application/json
```

```json
{
  "model": "default-chat",
  "messages": [
    { "role": "system", "content": "You are concise." },
    { "role": "user", "content": "Explain TokenPanel in one paragraph." }
  ],
  "max_tokens": 256,
  "temperature": 0.7
}
```

### Request body

Required:

- `model` - TokenPanel model alias.
- `messages` - non-empty array of messages.

Optional:

- `stream` - boolean. Default `false`.
- `temperature` - number.
- `max_tokens` - positive integer.
- `max_completion_tokens` - positive integer. Used when `max_tokens` is absent.
- `top_p` - number.
- `tools` - array. Forwarded to upstream adapter.
- `tool_choice` - any JSON value. Forwarded to upstream adapter.
- `stop` - string or array of strings.
- `response_format` - any JSON value. Forwarded to upstream adapter.
- `reasoning_effort` - `low`, `medium`, or `high`.
- `n` - accepted for schema compatibility, but TokenPanel currently returns one upstream response choice.
- `customerEmail` - management keys only. Optional email of a customer in the key's organization. When set, that customer is billed and rate-limited. When omitted on a management key, the call is org-internal (audit only; no customer debit). Ignored for customer keys. Stripped before upstream.

Only documented fields above are used by the public route. Unknown extra fields may parse but should not be relied on.

### Message shape

```json
{
  "role": "user",
  "content": "Hello"
}
```

Allowed roles:

- `system`
- `user`
- `assistant`
- `tool`

Content can be a string or an array of content parts:

```json
[
  { "type": "text", "text": "What is in this image?" },
  { "type": "image_url", "image_url": { "url": "https://example.com/image.png" } },
  { "type": "input_audio", "input_audio": { "data": "base64-audio-data" } }
]
```

Allowed content part types:

- `text`
- `image_url`
- `input_audio`

Tool messages may include:

```json
{
  "role": "tool",
  "tool_call_id": "call_123",
  "content": "tool result"
}
```

Assistant messages may include:

```json
{
  "role": "assistant",
  "content": "",
  "tool_calls": []
}
```

### Non-streaming response

```json
{
  "id": "chatcmpl_abc123",
  "object": "chat.completion",
  "created": 1767225600,
  "model": "default-chat",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "TokenPanel is a self-hosted AI reseller gateway...",
        "tool_calls": null
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 42,
    "completion_tokens": 30,
    "total_tokens": 72
  }
}
```

Usage may also include:

```json
{
  "reasoning_tokens": 128,
  "prompt_tokens_details": {
    "cached_tokens": 20
  }
}
```

Reasoning text is not returned as a separate non-streaming message field by TokenPanel. Reasoning token counts are returned when upstream reports them.

### Streaming request

```json
{
  "model": "default-chat",
  "stream": true,
  "messages": [
    { "role": "user", "content": "Write a haiku about databases." }
  ]
}
```

### Streaming response

TokenPanel returns Server-Sent Events:

```http
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive
X-Accel-Buffering: no
```

Example chunks:

```text
data: {"id":"chatcmpl-lx","object":"chat.completion.chunk","created":1767225600,"model":"default-chat","choices":[{"index":0,"delta":{"content":"Rows"},"finish_reason":null}]}

data: {"id":"chatcmpl-lx","object":"chat.completion.chunk","created":1767225600,"model":"default-chat","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: {"id":"chatcmpl-lx","object":"chat.completion.chunk","created":1767225600,"model":"default-chat","choices":[],"usage":{"prompt_tokens":12,"completion_tokens":18,"total_tokens":30}}

data: [DONE]
```

Streaming deltas may include:

- `content`
- `reasoning_content`
- `tool_calls`

Usage chunk is sent when upstream reports token usage.

## Reasoning models

Set:

```json
{
  "reasoning_effort": "medium",
  "max_completion_tokens": 1024
}
```

For OpenAI-compatible reasoning models, TokenPanel forwards:

- `reasoning_effort`
- `max_completion_tokens`

When reasoning is enabled, TokenPanel does not forward `temperature` or `top_p` to OpenAI-compatible upstreams because reasoning models often reject those fields. Frequency and presence penalties are also filtered inside the adapter if present.

## Tools

Tool definitions are passed through as `tools`.

Example:

```json
{
  "model": "default-chat",
  "messages": [
    { "role": "user", "content": "What is the weather in Paris?" }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get weather by city",
        "parameters": {
          "type": "object",
          "properties": {
            "city": { "type": "string" }
          },
          "required": ["city"]
        }
      }
    }
  ],
  "tool_choice": "auto"
}
```

Tool call support depends on the selected TokenPanel model and upstream provider entry.

## Multimodal input

OpenAI-compatible content arrays accept text, image URL, and input audio parts.

Example:

```json
{
  "model": "vision-chat",
  "messages": [
    {
      "role": "user",
      "content": [
        { "type": "text", "text": "Describe this image." },
        { "type": "image_url", "image_url": { "url": "https://example.com/photo.jpg" } }
      ]
    }
  ]
}
```

The model alias must point to an upstream model that supports the modality.

## Preflight checks

Before calling upstream, TokenPanel checks:

- Customer API key is active.
- Customer is active.
- Model alias exists and is active.
- API key model whitelist permits the alias.
- Estimated spend fits customer balance.
- Estimated tokens, requests, and spend fit rate limits.

Preflight estimate:

- Text prompt tokens are approximated as `ceil(chars / 4)`, minimum 1.
- Non-text parts add a fixed overhead.
- Completion cap uses request `max_tokens` or `max_completion_tokens`.
- If absent, model `limits.output` is used.
- If still absent, default cap is 4096.
- Spend estimate uses the highest active fallback-entry price to avoid under-reserving if failover lands on a more expensive provider.

## Billing

On successful upstream response:

- Usage is recorded.
- Customer balance is debited.
- Balance adjustment ledger row is created with reason `usage_debit`.
- Rate-limit counters are updated.

Charges are computed from actual upstream token usage:

- prompt tokens
- completion tokens
- reasoning tokens
- cache read tokens
- cache write tokens

See [Billing and Rate Limits](Billing-and-Rate-Limits).

## Error shape

Errors follow OpenAI's error contract, so OpenAI SDKs raise their usual exceptions (`BadRequestError`, `AuthenticationError`, `NotFoundError`, `RateLimitError`, `InternalServerError`, …):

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

Common errors:

- `400 validation_error` (`param` names the field)
- `401 invalid_api_key`
- `403 model_not_allowed`, `403 customer_inactive`, `403 missing_scope`
- `404 model_not_found`
- `429 rate_limit_exceeded` (with `Retry-After`)
- `429 insufficient_quota` (customer balance too low; OpenAI has no `402`)
- `502 provider_rejected`, `502 provider_unavailable`, `502 all_providers_failed`
- `503 no_active_providers`
- `504 provider_timeout`

Every error carries `x-should-retry`, which the OpenAI SDKs obey, so only temporary failures are retried. Messages are written by TokenPanel; the upstream provider's response is never forwarded. Mid-stream failures arrive as a final `data: {"error":{…}}` event. Full code table: [Errors](Errors).

Rate-limited responses include `Retry-After` when available.
