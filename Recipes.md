# Recipes

Common TokenPanel setup and integration flows.

## Create first admin

```bash
BASE=http://localhost:3000

curl "$BASE/admin/auth/signup" \
  -H "Content-Type: application/json" \
  -d '{
    "adminEmail": "admin@example.com",
    "adminUsername": "admin",
    "password": "change-this-password",
    "confirmPassword": "change-this-password"
  }'
```

Save `token` from the response:

```bash
ADMIN_TOKEN="<jwt>"
```

## Login as admin

```bash
BASE=http://localhost:3000

curl "$BASE/admin/auth/login" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "admin",
    "password": "change-this-password"
  }'
```

## Create provider

OpenAI-compatible provider:

```bash
curl "$BASE/admin/providers" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "OpenAI",
    "sdkType": "openai-compatible",
    "apiKey": "sk-your-upstream-key",
    "baseUrl": "https://api.openai.com/v1"
  }'
```

Anthropic-compatible provider:

```bash
curl "$BASE/admin/providers" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Anthropic",
    "sdkType": "anthropic-compatible",
    "apiKey": "sk-ant-your-upstream-key",
    "baseUrl": "https://api.anthropic.com/v1"
  }'
```

## Discover upstream models

```bash
PROVIDER_ID="66f..."

curl "$BASE/admin/providers/$PROVIDER_ID/discover-models" \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

## Create customer-facing model alias

```bash
curl "$BASE/admin/models" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "aliasId": "default-chat",
    "displayName": "Default Chat",
    "entries": [
      {
        "providerId": "'"$PROVIDER_ID"'",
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
    "currency": "USD"
  }'
```

## Add fallback provider entry

```bash
MODEL_ID="66f..."
FALLBACK_PROVIDER_ID="66f..."

curl "$BASE/admin/models/$MODEL_ID/entries" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "providerId": "'"$FALLBACK_PROVIDER_ID"'",
    "upstreamModelId": "claude-sonnet",
    "priority": 1,
    "active": true,
    "price": {
      "inputUnitsPerMillion": 300,
      "outputUnitsPerMillion": 1500
    }
  }'
```

Fallback behavior:

- Lowest `priority` is tried first.
- Inactive entries are skipped.
- 502-like upstream failures move to next active entry.
- Settlement bills according to the entry that served the request.

## Create customer

Customers always start at zero balance. Credit funds with the balance endpoint after create.

```bash
curl "$BASE/admin/customers" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "externalId": "cus_123",
    "name": "Acme Customer",
    "email": "customer@example.com"
  }'
```

## Top up customer balance

```bash
CUSTOMER_ID="66f..."

curl "$BASE/admin/customers/$CUSTOMER_ID/balance" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "amountUnits": 2500,
    "currency": "USD",
    "reason": "topup",
    "note": "Manual top-up"
  }'
```

## Create customer API key

```bash
curl "$BASE/admin/api-keys" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "customerId": "'"$CUSTOMER_ID"'",
    "name": "Production key",
    "modelWhitelist": ["default-chat"]
  }'
```

Save response field `key`:

```bash
CUSTOMER_API_KEY="tp_live_..."
```

The full key is shown once.

## Create management API key

Requires `management_keys:write`. Creates a `tp_mgmt_...` key for server-to-server automation. Actors may only grant scopes they hold panel permission for.

```bash
curl "$BASE/admin/management-keys" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "billing-sync",
    "scopes": [
      "customers:read",
      "customers:write",
      "balances:read",
      "balances:write",
      "plans:read",
      "subscriptions:write",
      "usage:read",
      "models:read"
    ]
  }'
```

Save response field `key` once:

```bash
MGMT_KEY="tp_mgmt_..."
```

Optional: add `"chat:write"` if this integration will call `/v1/chat/completions` or `/v1/messages`.

Scope values are defined in `@tokenpanel/contracts` (`MANAGEMENT_SCOPES`).

## Management API: search, create, top up, suspend

```bash
# Search customers (org-scoped; no dedicated email lookup route)
curl "$BASE/api/management/customers?q=customer%40example.com" \
  -H "Authorization: Bearer $MGMT_KEY"

# Create customer (always zero balance; needs customers:write)
curl "$BASE/api/management/customers" \
  -H "Authorization: Bearer $MGMT_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Acme Customer",
    "email": "customer@example.com",
    "externalId": "cus_123"
  }'

CUSTOMER_ID="66f..."

# Top up (balances:write) — required after create to fund the account
curl "$BASE/api/management/customers/$CUSTOMER_ID/balance" \
  -H "Authorization: Bearer $MGMT_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "amountUnits": 5000,
    "currency": "USD",
    "reason": "topup",
    "note": "Invoice paid"
  }'

# Suspend via PATCH
curl -X PATCH "$BASE/api/management/customers/$CUSTOMER_ID" \
  -H "Authorization: Bearer $MGMT_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "status": "suspended" }'
```

## Management API: attributed /v1 chat

Requires `chat:write` on the management key. `customerEmail` bills that customer inside the key's org.

```bash
curl "$BASE/v1/chat/completions" \
  -H "Authorization: Bearer $MGMT_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "default-chat",
    "customerEmail": "customer@example.com",
    "messages": [
      { "role": "user", "content": "Write a one-sentence product tagline." }
    ],
    "max_tokens": 128
  }'
```

Omit `customerEmail` for org-internal/audit-only calls (no customer debit, no rate-limit counters).

## Call OpenAI-compatible API with curl

```bash
curl "$BASE/v1/chat/completions" \
  -H "Authorization: Bearer $CUSTOMER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "default-chat",
    "messages": [
      { "role": "user", "content": "Write a one-sentence product tagline." }
    ],
    "max_tokens": 128
  }'
```

## Call OpenAI-compatible API with SDK

```ts
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.TOKENPANEL_API_KEY,
  baseURL: "https://your-tokenpanel-domain.example/v1",
});

const response = await client.chat.completions.create({
  model: "default-chat",
  messages: [
    { role: "user", content: "Write a one-sentence product tagline." },
  ],
  max_tokens: 128,
});

console.log(response.choices[0]?.message.content);
```

## Stream OpenAI-compatible response

```ts
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.TOKENPANEL_API_KEY,
  baseURL: "https://your-tokenpanel-domain.example/v1",
});

const stream = await client.chat.completions.create({
  model: "default-chat",
  stream: true,
  messages: [
    { role: "user", content: "Count to five slowly." },
  ],
});

for await (const chunk of stream) {
  const text = chunk.choices[0]?.delta?.content;
  if (text) process.stdout.write(text);
}
```

## Call Anthropic-compatible API with curl

```bash
curl "$BASE/v1/messages" \
  -H "Authorization: Bearer $CUSTOMER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "default-chat",
    "max_tokens": 128,
    "messages": [
      { "role": "user", "content": "Write a one-sentence product tagline." }
    ]
  }'
```

## Stream Anthropic-compatible response with curl

```bash
curl -N "$BASE/v1/messages" \
  -H "Authorization: Bearer $CUSTOMER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "default-chat",
    "max_tokens": 128,
    "stream": true,
    "messages": [
      { "role": "user", "content": "Count to five slowly." }
    ]
  }'
```

## Create rate-limited plan

```bash
curl "$BASE/admin/plans" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Starter",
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
        "id": "daily-requests",
        "windowSeconds": 86400,
        "dimension": "requests",
        "capValue": 10000,
        "scope": "customer",
        "active": true
      },
      {
        "id": "daily-spend",
        "windowSeconds": 86400,
        "dimension": "spend_units",
        "capValue": 5000,
        "scope": "customer",
        "currency": "USD",
        "active": true
      }
    ]
  }'
```

## Subscribe customer to plan

```bash
PLAN_ID="66f..."

curl "$BASE/admin/customers/$CUSTOMER_ID/subscription" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "planId": "'"$PLAN_ID"'"
  }'
```

## Check customer usage

```bash
curl "$BASE/admin/customers/$CUSTOMER_ID/usage?from=2026-01-01T00%3A00%3A00.000Z" \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

## Revoke customer API key

```bash
API_KEY_ID="66f..."

curl -X DELETE "$BASE/admin/api-keys/$API_KEY_ID" \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

Revoked keys return `401` on public `/v1/*` calls.

## Suspend customer

```bash
curl -X PATCH "$BASE/admin/customers/$CUSTOMER_ID" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "status": "suspended"
  }'
```

Suspended customers return `403` on public `/v1/*` calls.

## Invite operator

```bash
curl "$BASE/admin/invites" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "teammate@example.com",
    "role": "member",
    "ttlHours": 168
  }'
```

Send returned `token` to invited user through your own secure channel.
