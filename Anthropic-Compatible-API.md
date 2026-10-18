# Anthropic-Compatible API

TokenPanel exposes an Anthropic-compatible messages API for customer applications.

Base URL:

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

Management keys require `chat:write`. Optional body field `customerEmail` attributes billing to a customer in the key's organization. See [Management API](Management-API#management-keys-on-public-v1).

## Supported endpoint

- `POST /v1/messages`

Other Anthropic endpoints are not currently part of the supported public API.

## Curl example

```bash
curl https://your-tokenpanel-domain.example/v1/messages \
  -H "Authorization: Bearer tp_live_your_customer_key" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "default-chat",
    "max_tokens": 256,
    "messages": [
      {
        "role": "user",
        "content": "Explain TokenPanel in one paragraph."
      }
    ]
  }'
```

## POST /v1/messages

Creates a message through the configured TokenPanel model alias. TokenPanel routes the call to the first active provider entry in priority order and falls back to later entries if upstream calls fail.

### Request

```http
POST /v1/messages
Authorization: Bearer tp_live_your_customer_key
Content-Type: application/json
```

```json
{
  "model": "default-chat",
  "max_tokens": 512,
  "system": "You are concise.",
  "messages": [
    {
      "role": "user",
      "content": "Write a short onboarding checklist."
    }
  ]
}
```

### Request body

Required:

- `model` - TokenPanel model alias.
- `messages` - non-empty array.
- `max_tokens` - positive integer.

Optional:

- `system` - string or array. Arrays are stringified before provider routing.
- `stream` - boolean. Default `false`.
- `temperature` - number.
- `top_p` - number.
- `stop_sequences` - array of strings.
- `tools` - array.
- `tool_choice` - any JSON value.
- `customerEmail` - management keys only. Optional email of a customer in the key's organization for billing attribution. Ignored for customer keys. Stripped before upstream.

Only documented fields above are used by the public route. Unknown extra fields may parse but should not be relied on.

### Message shape

```json
{
  "role": "user",
  "content": "Hello"
}
```

Allowed roles:

- `user`
- `assistant`

Content can be a string or an array of content blocks.

Text block:

```json
{
  "type": "text",
  "text": "Describe this image."
}
```

Image block:

```json
{
  "type": "image",
  "source": {
    "type": "base64",
    "media_type": "image/png",
    "data": "base64-image-data"
  }
}
```

The public route accepts `tool_use` and `tool_result` block types in request content, but they are not pass-through input blocks. They are currently translated to empty text placeholders. Use top-level `tools` and `tool_choice` for tool-capable upstream calls.

Image support depends on the TokenPanel model alias and upstream provider entry. Text is the primary compatibility path.

### Non-streaming response

```json
{
  "id": "msg_abc123",
  "type": "message",
  "role": "assistant",
  "model": "default-chat",
  "content": [
    {
      "type": "text",
      "text": "TokenPanel is a self-hosted AI reseller gateway..."
    }
  ],
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 42,
    "output_tokens": 30
  }
}
```

Usage may also include:

```json
{
  "cache_read_input_tokens": 20,
  "cache_creation_input_tokens": 8
}
```

If the upstream returns tool calls, TokenPanel maps them to `tool_use` blocks:

```json
{
  "type": "tool_use",
  "id": "call_123",
  "name": "get_weather",
  "input": {
    "city": "Paris"
  }
}
```

### Streaming request

```json
{
  "model": "default-chat",
  "max_tokens": 256,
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
X-Accel-Buffering: no
```

Example event stream:

```text
event: message_start
data: {"type":"message_start","message":{"id":"msg_lx","type":"message","role":"assistant","model":"default-chat","content":[],"stop_reason":null,"stop_sequence":null,"usage":{"input_tokens":0,"output_tokens":0}}}

event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"Rows"}}

event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"end_turn","stop_sequence":null},"usage":{"output_tokens":18}}

event: message_stop
data: {"type":"message_stop"}
```

Thinking/reasoning deltas may be emitted as:

```text
event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"..."}}
```

## Thinking / reasoning

The public Anthropic-compatible route does not accept a direct `thinking` field. Reasoning can be enabled by the TokenPanel model/provider path when the internal request carries reasoning effort.

When Anthropic-compatible upstream thinking is enabled by TokenPanel internals:

- `low` maps to 2048 budget tokens.
- `medium` maps to 8192 budget tokens.
- `high` maps to 16384 budget tokens.
- `max_tokens` is increased if needed so it is greater than thinking budget.
- `temperature`, `top_p`, and `stop_sequences` are omitted because Anthropic thinking mode requires default temperature behavior.

For public `/v1/messages` callers today, treat thinking output as provider/model-dependent and read `thinking_delta` if it appears in the stream.

## Tools

Top-level tools are accepted:

```json
{
  "model": "default-chat",
  "max_tokens": 512,
  "messages": [
    { "role": "user", "content": "What is the weather in Paris?" }
  ],
  "tools": [
    {
      "name": "get_weather",
      "description": "Get weather by city",
      "input_schema": {
        "type": "object",
        "properties": {
          "city": { "type": "string" }
        },
        "required": ["city"]
      }
    }
  ],
  "tool_choice": { "type": "auto" }
}
```

Tool support depends on the selected TokenPanel model and upstream provider entry.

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
- Completion cap uses request `max_tokens`.
- Spend estimate uses the highest active fallback-entry price.

## Billing

On successful upstream response:

- Usage is recorded.
- Customer balance is debited.
- Balance adjustment ledger row is created with reason `usage_debit`.
- Rate-limit counters are updated.

Charges are computed from actual upstream token usage:

- input tokens
- output tokens
- cache read tokens
- cache creation/write tokens

See [Billing and Rate Limits](Billing-and-Rate-Limits).

## Error shape

Errors follow Anthropic's error contract, so Anthropic SDKs raise their usual exceptions:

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

`error.type` follows Anthropic's status table: `400 invalid_request_error`, `401 authentication_error`, `402 billing_error`, `403 permission_error`, `404 not_found_error`, `413 request_too_large`, `429 rate_limit_error`, `504 timeout_error`, other `5xx` `api_error`. `error.code` is TokenPanel's code (for example `insufficient_balance`, `provider_rejected`); `details` may carry extra context.

Rate-limited responses include `Retry-After`. Every error carries `x-should-retry`, which the Anthropic SDKs obey. Mid-stream failures arrive as `event: error` with the same body. Messages are written by TokenPanel; the upstream provider's response is never forwarded. See [Errors](Errors).
