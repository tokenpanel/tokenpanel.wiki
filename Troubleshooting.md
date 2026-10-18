# Troubleshooting

Common problems and fixes.

## API health check fails

Run:

```bash
curl http://localhost:3000/health
```

Expected when MongoDB is reachable:

```json
{
  "status": "ok"
}
```

If MongoDB is unreachable the API returns `503`:

```json
{
  "status": "unavailable"
}
```

If it fails:

- Check API container logs: `bun run docker:logs` or `tokenpanel logs -f`.
- Confirm MongoDB is running.
- Confirm `JWT_SECRET` is set.
- Confirm `MONGODB_URI` and `MONGODB_DB` are correct.
- Confirm MongoDB replica set is initiated.

## API exits on boot with JWT_SECRET error

Symptom:

```text
JWT_SECRET not set. Add it to .env (random 32+ char string).
```

Fix:

```bash
bun -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Set result as:

```text
JWT_SECRET=<generated-secret>
```

Restart API.

Do not rotate production `JWT_SECRET` casually. It also derives provider API-key encryption.

## MongoDB migration failed

API runs pre-deploy migrations before serving traffic. If migration fails:

- Confirm MongoDB is reachable.
- Confirm MongoDB is running as a replica set.
- Check migration logs.
- Run `tokenpanel doctor` in production.
- Run `cd packages/db && bun run db:status` from a checkout.

For local Docker:

```bash
bun run docker:logs
bun run docker:restart
```

If local data is disposable:

```bash
bun run docker:reset
```

This wipes the local MongoDB volume.

## Mongo transaction errors

TokenPanel billing settlement uses MongoDB transactions. Transactions require a replica set.

Docker Compose starts MongoDB as a single-node replica set automatically.

For non-Docker local dev:

```bash
mongod --replSet rs0
mongosh --eval 'rs.initiate({_id:"rs0",members:[{_id:0,host:"localhost:27017"}]})'
```

## First-run signup returns setup_already_complete

`POST /admin/auth/signup` only works when zero users exist.

Use login:

```bash
curl http://localhost:3000/admin/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"..."}'
```

For local disposable data, reset Docker:

```bash
bun run docker:reset
```

## Login returns too_many_attempts

Login throttle is active.

Response includes:

```http
Retry-After: <seconds>
```

Wait before retrying. Check credentials before retrying repeatedly.

## Reading error responses

Public API (`/v1/*`) errors use the OpenAI or Anthropic error format; the code is `error.code`. Management API examples below show its version 1 format; clients sending `TokenPanel-Version: 2`, and the Admin API, get `{"error":{"code":"…","message":"…"}}`. See [Errors](Errors).

## Public API returns unauthorized

Response (`401`, OpenAI format):

```json
{
  "error": {
    "message": "Missing or invalid credentials.",
    "type": "invalid_request_error",
    "param": null,
    "code": "invalid_api_key"
  }
}
```

Check:

- Header is exactly `Authorization: Bearer tp_live_...` (customer) or `tp_mgmt_...` (management automation).
- Full key was saved from creation response.
- Key status is `active`.
- Key was not revoked.
- No extra whitespace in token.
- You are not using admin JWT on `/v1/*`.
- You are not using customer API key on `/admin/*` or `/api/management/*`.
- For management keys on chat routes, the key includes `chat:write`.
- For management keys on `GET /v1/models`, the key includes `models:read` or `chat:write`.

Remember: full customer and management API keys are shown once. Later admin responses only show prefix.

## Management API returns unauthorized

```json
{
  "error": "unauthorized"
}
```

Check:

- Header is `Authorization: Bearer tp_mgmt_...` (not JWT, not `tp_live_`).
- Key was created with `POST /admin/management-keys` and status is `active`.
- Full secret was stored at create time.
- You are calling `/api/management/*`, not `/admin/*`.

## Management API returns missing_scope

```json
{
  "error": "forbidden",
  "reason": "missing_scope"
}
```

The key is valid but lacks the scope for that route. Patch scopes:

```bash
curl "$BASE/admin/management-keys/$KEY_ID" \
  -X PATCH \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "scopes": ["customers:read", "customers:write", "balances:write"] }'
```

Customers always start at zero balance. Funding requires `balances:write` on `POST /api/management/customers/:id/balance` (or the admin balance endpoint). `startingBalance` on create is rejected.

## Public API returns customer_inactive

Response (`403`): `error.code` is `customer_inactive`.

Common causes:

- Customer status is `suspended` or `closed`.
- Customer referenced by API key no longer exists.

Fix:

- Check customer status in admin panel or `GET /admin/customers/:id`.
- Set status to `active` if appropriate.

## Public API returns model_not_found

OpenAI-compatible example:

```json
{
  "error": {
    "code": "model_not_found",
    "message": "Model 'default-chat' not found or inactive"
  }
}
```

Check:

- Requested `model` is TokenPanel alias, not upstream model ID.
- Model exists in active organization.
- Model `active` is true.
- You are using customer API key from same organization.

List visible models:

```bash
curl "$BASE/v1/models" \
  -H "Authorization: Bearer $CUSTOMER_API_KEY"
```

## Public API returns model_not_allowed

Cause: API key model whitelist does not include requested alias.

Fix:

- Add alias to `modelWhitelist`.
- Or set `modelWhitelist` to empty array to allow all active org models.

## Public API returns insufficient_balance

OpenAI-compatible routes return `429` with `code: insufficient_quota` (OpenAI has no `402`); `/v1/messages` returns `402 billing_error`. Neither is retried by SDKs (`x-should-retry: false`).

Cause: preflight estimated spend exceeds customer balance.

Fix:

- Top up customer balance.
- Lower `max_tokens` or `max_completion_tokens`.
- Reduce model price.
- Use cheaper model alias.
- Check customer balance currency matches model currency.

## Public API returns currency_mismatch

Cause: customer balance currency differs from model currency.

Fix:

- Top up or adjust customer balance in model currency.
- Or change model currency/pricing to match your billing policy.

## Public API returns rate_limited

OpenAI-compatible `code` is `rate_limit_exceeded`. The response includes `Retry-After` and, under `error.details`:

```json
{
  "retryAfterSeconds": 60,
  "dimension": "tokens",
  "cap": 100000,
  "current": 99000,
  "windowSeconds": 86400
}
```

Fix:

- Wait for `Retry-After`.
- Increase plan limit.
- Change customer plan.
- Reduce prompt size or completion cap.
- Use a different key/customer only if that matches your business rules.

## Public API returns a provider error

Applications never see why the provider failed: they get `provider_rejected`, `provider_unavailable`, `all_providers_failed`, `provider_protocol` or `provider_timeout` with TokenPanel's message. This is deliberate: provider responses can contain account details or prompts.

To see the provider's actual reason, reproduce the call in the admin **Playground** with the same model. The error panel shows the provider's HTTP status and its response message (from the Admin API `upstream` field). Admin API responses for provider discovery and catalog sources include the same `upstream` detail.

## Public API returns all_providers_failed

Cause: every active provider entry failed.

Check:

- Provider API key is valid.
- Provider `baseUrl` is correct.
- Upstream model ID exists on that provider.
- Provider is active.
- Model entry is active.
- Upstream provider has quota.
- Network can reach upstream provider.

For OpenAI-compatible providers, base URL usually ends in `/v1`.

For Anthropic-compatible providers, base URL usually ends in `/v1`.

## Public API returns no_active_providers

Returned as `503`.

Cause: model exists, but no active provider entries are configured.

Fix:

- Add an entry with `POST /admin/models/:id/entries`.
- Or reactivate at least one existing entry.

## Provider discovery fails

Endpoint:

```text
GET /admin/providers/:id/discover-models
```

Common causes:

- Wrong `sdkType`.
- Wrong `baseUrl`.
- Invalid upstream API key.
- Provider has no `/models` endpoint.
- Upstream provider blocks request.

Fix:

- Read the error's `upstream` field (provider HTTP status and redacted response body); the admin panel shows its message.
- Test provider key directly against upstream.
- Confirm `baseUrl`.
- Confirm adapter: `GET /admin/providers/adapters`.

## Admin route returns forbidden

Cause:

- Current active organization role is `member`.
- Endpoint requires `admin`.

Fix:

- Switch to organization where user is admin.
- Ask org admin to invite/update role.

Check organizations:

```bash
curl "$BASE/admin/organizations" \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

Switch:

```bash
curl "$BASE/admin/organizations/switch" \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"organizationId":"66f..."}'
```

Use returned token for future calls.

## Admin route returns unauthorized after org switch

Use the new JWT returned by `POST /admin/organizations/switch`. Old token remains scoped to previous active organization.

## API returns HTML for a missing route

Browser navigations may receive admin SPA fallback when `Accept: text/html`.

API clients should send:

```http
Accept: application/json
```

Then missing routes return:

```json
{
  "error": "not_found"
}
```

## CORS failure in browser

If admin and API are on different origins, set:

```text
CORS_ORIGINS=https://admin.example.com
```

For multiple origins:

```text
CORS_ORIGINS=https://admin.example.com,https://ops.example.com
```

Restart API after changing env.

## Streaming response stalls behind reverse proxy

TokenPanel sets:

```http
X-Accel-Buffering: no
```

If streaming still buffers:

- Check reverse proxy buffering settings.
- Disable response buffering for `/v1/chat/completions` and `/v1/messages`.
- Use `curl -N` to verify stream from origin.

## Anthropic image input does not work with an upstream provider

The public route accepts Anthropic image blocks and converts them internally. Upstream compatibility depends on selected provider adapter and provider expectations.

Fix:

- Use text-only request to verify base path.
- Confirm model supports image input.
- Test image request directly with upstream provider.
- Prefer OpenAI-compatible image content for OpenAI-compatible provider entries.

## Production config not applying

Operator config is `/etc/tokenpanel/tokenpanel.yml`. Generated files under `/etc/tokenpanel/generated/` must not be edited by hand.

After changing `tokenpanel.yml`:

```bash
tokenpanel config render
tokenpanel restart
```

`tokenpanel update` re-renders config from the target release automatically. Check:

```bash
tokenpanel config status
tokenpanel doctor
```
