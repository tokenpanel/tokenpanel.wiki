# TokenPanel

TokenPanel is an open-source AI reseller gateway with customer billing, usage controls, model aliases, provider fallback chains, and a self-hosted admin panel.

Use TokenPanel when you want to sell or operate AI access for customers without exposing upstream provider credentials directly. Customers call TokenPanel using OpenAI-compatible or Anthropic-compatible APIs. Operators manage providers, models, customers, balances, subscriptions, API keys, and rate limits.

## Start here

- [Installation](Installation) - install TokenPanel for production or local development.
- [Self-Hosting](Self-Hosting) - deployment layout, operations, backups, updates, and migrations.
- [API Overview](API-Overview) - public API surfaces, auth methods, base URLs, and compatibility notes.
- [OpenAI-Compatible API](OpenAI-Compatible-API) - `/v1/models` and `/v1/chat/completions`.
- [Anthropic-Compatible API](Anthropic-Compatible-API) - `/v1/messages`.
- [Management API](Management-API) - `/api/management/*` (management keys) and `/admin/*` (admin JWTs) for self-hosters.
- [Billing and Rate Limits](Billing-and-Rate-Limits) - balance debits, usage records, fallback pricing, and 429 behavior.
- [Errors](Errors) - error shapes and common status codes.
- [Recipes](Recipes) - SDK examples and common setup flows.
- [Troubleshooting](Troubleshooting) - common install, API, billing, and upstream-provider issues.

## API surfaces

TokenPanel exposes three supported API surfaces:

1. **Public customer API** under `/v1/*`

   Customer-facing applications call this with customer API keys (`tp_live_...`). Management keys (`tp_mgmt_...`) with `chat:write` may also call chat endpoints; see [Management API](Management-API).

2. **Management API** under `/api/management/*`

   Server-to-server automation for customer lifecycle, balances, plans, usage, and model discovery. Uses management API keys (`tp_mgmt_...`) with fine-grained scopes. Create keys via the Admin API.

3. **Admin API** under `/admin/*`

   Full operator/admin panel control: auth, organizations, providers, models, plans, customer API keys, invites, and management-key lifecycle. Uses admin/member JWTs.

Dashboard-only implementation details are intentionally not documented here. The wiki focuses on stable user-facing behavior.

## Core concepts

- Organization: tenant operating TokenPanel.
- Provider: upstream AI service config, such as OpenAI-compatible or Anthropic-compatible.
- Model: customer-facing alias, such as `default-chat`, mapped to one or more provider entries.
- Provider entry: one upstream model on one provider, with priority and optional price/cost overrides.
- Customer: end-user account with balance, status, subscriptions, API keys, and usage.
- Customer API key: bearer token (`tp_live_...`) used for `/v1/*` calls. Raw key is shown once on creation.
- Management API key: org-scoped bearer token (`tp_mgmt_...`) for `/api/management/*` and optional `/v1/*` automation. Scoped allow-list; raw key shown once.
- Plan: subscription plan with included credit, included tokens, and rate-limit rules.
- Usage record: append-only billable AI call record.
- Balance adjustment: append-only ledger row for top-ups, refunds, adjustments, and usage debits.

## Request flow

1. Customer sends request to `/v1/chat/completions` or `/v1/messages` with `Authorization: Bearer tp_live_...`.
2. TokenPanel authenticates the customer API key and checks customer status.
3. TokenPanel resolves the requested model alias.
4. TokenPanel checks model whitelist, balance, and rate limits before calling upstream.
5. TokenPanel calls the first active provider entry in priority order.
6. If an upstream provider fails, TokenPanel tries the next active entry.
7. On success, TokenPanel records usage, debits balance, records a balance ledger row, and updates rate-limit counters.

## Compatibility summary

- OpenAI-compatible:
  - `GET /v1/models`
  - `POST /v1/chat/completions`
  - Streaming and non-streaming supported.
  - Text, image URL, audio input, tools, response format, stop, temperature, `top_p`, and `reasoning_effort` are accepted.

- Anthropic-compatible:
  - `POST /v1/messages`
  - Streaming and non-streaming supported.
  - Text and image input supported. Tool fields are accepted where they can be translated.
  - `system`, `max_tokens`, `temperature`, `top_p`, `stop_sequences`, tools, and tool choice are accepted.

## License

TokenPanel is AGPL-3.0-only. If you modify TokenPanel and offer it as a hosted network service, review AGPL obligations for providing corresponding source code.
