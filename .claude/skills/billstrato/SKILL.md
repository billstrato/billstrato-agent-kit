---
name: billstrato
description: Integrate or change billing with Billstrato (subscriptions, one-time purchases, credits, paywalls, checkout, in-app purchases, webhooks, entitlement checks) across Stripe, PayPal, Mollie, Klarna, the App Store and Google Play. Use when the user wants payments, a paywall, subscriptions, entitlements, credits, refunds or billing webhooks, or mentions Billstrato or RevenueCat.
---

# Billstrato integration

Billstrato is one billing layer for Stripe, PayPal, Mollie, Klarna, the App Store and Google Play. The app asks one question, "may this customer use X right now?", and Billstrato answers it for every provider.

## Before writing code

1. Read https://billstrato.com/llms.txt and https://billstrato.com/docs/agents.md.
2. Keep https://billstrato.com/atlas.json at hand: events with payloads, subscription states, transitions, every error code with what to do, provider limits. Look things up there instead of guessing.
3. If the `billstrato` MCP server is connected, prefer its tools (`search_docs`, `get_atlas`, `generate_integration_plan`, catalog tools, `simulate_scenario`). Otherwise use the official SDK for the stack: `@billstrato/sdk` (Node, browser, React), `github.com/billstrato/billstrato-go`, `billstrato` (Python), `billstrato` / `billstrato_flutter` (Dart, Flutter). Run `generate_integration_plan` or read the SDK page for the stack.
4. Check for `BILLSTRATO_SECRET_KEY` (sk_test_…) in the environment. If there is none, ask the human to create one in the console (sandbox) and stop before anything that needs it.

## Workflow

1. **Model**: entitlements (what customers may use), products with prices (what is sold), one default offering (what the paywall shows). Put it in a script that runs on every deploy (catalog writes are declarative) or create it with the MCP tools. Products only some customers may buy (credit top-ups for Pro) get `requires_entitlement: "pro"`; the checkout refuses everyone else with 409 `entitlement_required_to_buy`, and store apps hide the product themselves. When a plan refills the balance customers also top up, `credit_policy: "reset_plan"` keeps the bought credits, `"reset"` clears them too: ask the human which one.
2. **Identify**: the app's own user id is `app_user_id`. Anonymous visitors get anonymous customers, merged on sign-up with `POST /customers/alias`.
3. **Gate**: read entitlements (`GET /customers/info` on the server, `/client/customer` or the client SDK in apps). Never compare product ids.
4. **Sell**: web with `POST /checkout/create` (provider-hosted page). iOS and Android through StoreKit 2 and Play Billing, then send the transaction to Billstrato. No web checkout inside iOS apps.
5. **Listen**: one webhook endpoint; verify `Billstrato-Signature` with the SDK; dedupe on the event id; handle `customer.entitlements_changed` at least, and every other access-changing event from the atlas the product needs.
6. **Manage**: offer `POST /subscriptions/manage_link` for cancel and payment method.
7. **Test**: `POST /events/simulate` with scenarios (renewal, billing_issue, billing_recovered, refund, chargeback, expire, family_shared). Assert the app's behaviour for each.
8. **Hand over**: tell the human what only they can do (connect providers in the console, accept the DPA, add live keys and the production webhook URL).

## Guardrails

- Secret keys only server-side, from the environment. Never commit keys.
- Sandbox only, unless the human explicitly says to use production. The MCP server refuses live keys unless `BILLSTRATO_ALLOW_PRODUCTION=1`.
- Idempotency-Key on writes; retry only 409 request_in_progress, 429 and 5xx.
- Minor units for amounts. One currency per checkout.
- When an error code is unclear, look it up in atlas.json (`errors[].what_to_do`).
