# TokenPanel

TokenPanel is an open-source AI reseller gateway with customer billing, usage controls, model aliases, provider fallback chains, and a self-hosted admin panel.

Use TokenPanel when you want to sell or operate AI access for customers without exposing upstream provider credentials directly. Customers call TokenPanel using OpenAI-compatible or Anthropic-compatible APIs. Operators manage providers, models, customers, balances, subscriptions, API keys, and rate limits.

## Start here

- [Installation](Installation) - install TokenPanel for production or local development.
- [Self-Hosting](Self-Hosting) - deployment layout, operations, backups, updates, and migrations.
- [API Overview](API-Overview) - public API surfaces, auth methods, base URLs, and compatibility notes.
- [OpenAI-Compatible API](OpenAI-Compatible-API) - `/v1/models` and `/v1/chat/completions`.
- [Anthropic-Compatible API](Anthropic-Compatible-API) - `/v1/messages`.
- [Management API](Management-API) - supported operator automation endpoints for self-hosters.
- [Billing and Rate Limits](Billing-and-Rate-Limits) - balance debits, usage records, fallback pricing, and 429 behavior.
- [Errors](Errors) - error shapes and common status codes.
- [Recipes](Recipes) - SDK examples and common setup flows.
- [Troubleshooting](Troubleshooting) - common install, API, billing, and upstream-provider issues.

## API surfaces

TokenPanel exposes two supported API surfaces:

1. Public customer API under `/v1/*`

   This is the API your customer-facing applications call. It uses customer API keys that start with `tp_live_`.

2. Management API under `/admin/*`

   This is for self-hosters and operators automating setup or administration. It uses admin user JWTs. It is not intended as an unauthenticated public customer API.

Dashboard-only implementation details are intentionally not documented here. The wiki focuses on stable user-facing behavior.

## Core concepts

- Organization: tenant operating TokenPanel.
- Provider: upstream AI service config, such as OpenAI-compatible or Anthropic-compatible.
- Model: customer-facing alias, such as `default-chat`, mapped to one or more provider entries.
- Provider entry: one upstream model on one provider, with priority and optional price/cost overrides.
- Customer: end-user account with balance, status, subscriptions, API keys, and usage.
- Customer API key: bearer token used for `/v1/*` calls. Raw key is shown once on creation.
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
