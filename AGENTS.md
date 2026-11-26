# Billing: Billstrato

<!-- Copy this section into your repository's AGENTS.md or CLAUDE.md. -->

This project bills through [Billstrato](https://billstrato.com): one API and one signed webhook for Stripe, PayPal, Mollie, Klarna, the App Store and Google Play.

**Where the knowledge is**

- https://billstrato.com/llms.txt: the map, with every docs page as markdown.
- https://billstrato.com/docs/agents.md: the integration workflow.
- https://billstrato.com/atlas.json: every event (with payload), subscription state, transition, error code (with what to do), provider limit and retry rule. Check it before guessing.
- https://billstrato.com/openapi.json: every route and field.
- MCP server: `npx -y @billstrato/mcp` (env `BILLSTRATO_SECRET_KEY`, sandbox key).

**Rules**

- Gate features on **entitlements** (`pro`, `coins`), never on product ids or prices.
- Identify customers by our own user id (`app_user_id`).
- Secret keys (`sk_…`) only on the server, from the environment (`BILLSTRATO_SECRET_KEY`). Apps use the publishable key (`pk_…`) and a customer token from `POST /customers/session`.
- Catalog changes (entitlements, products, offerings) go through the catalog script / MCP calls, which are declarative and run on every deploy.
- Send an `Idempotency-Key` on writes; retry only 409 `request_in_progress`, 429 and 5xx with the same key.
- Webhooks: verify `Billstrato-Signature`, store the event id and skip repeats, do slow work after answering 2xx. `customer.entitlements_changed` carries the full list of what a customer may use.
- Amounts are integers in minor units; currencies ISO 4217.
- iOS apps sell through StoreKit only (App Review 3.1.1); send the transaction to `POST /client/receipts/app_store`.
- Sandbox first. Never use live keys, change production prices or touch real customers without the human's go.
- Test with sandbox scenarios: `POST /events/simulate` (renewal, billing_issue, refund, chargeback, family_shared, …).
