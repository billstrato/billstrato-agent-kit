# The prompt

Paste this into your coding agent (Claude Code, Cursor, Codex, Windsurf, Copilot):

> Integrate Billstrato (one billing layer for Stripe, PayPal, Mollie, Klarna, the App Store and Google Play) into this project. First read https://billstrato.com/llms.txt and https://billstrato.com/docs/agents.md and follow its workflow. Use the Billstrato MCP server if it is available (npx -y @billstrato/mcp), otherwise the official Billstrato SDK for this stack. Work in the sandbox only, with an sk_test_ key from the environment, never hard-coded: model the catalog as entitlements, products and one offering; gate features on entitlements, never on product ids; add the paywall and the checkout; verify webhook signatures and handle every event from https://billstrato.com/atlas.json that changes access; then test with sandbox scenarios. Ask me before you touch production keys, prices or real customers.
