# Billstrato agent kit

Everything a coding agent needs to integrate [Billstrato](https://billstrato.com), in the formats agents load on their own.

| File | For |
|---|---|
| [`PROMPT.md`](PROMPT.md) | The one paragraph to paste into any agent. |
| [`AGENTS.md`](AGENTS.md) | Copy the section into your repository's `AGENTS.md` or `CLAUDE.md`. |
| [`.claude/skills/billstrato/SKILL.md`](.claude/skills/billstrato/SKILL.md) | Claude Code skill: copy the folder into your project's `.claude/skills/` (or `~/.claude/skills/`). |
| [`.cursor/rules/billstrato.mdc`](.cursor/rules/billstrato.mdc) | Cursor rule: copy into `.cursor/rules/`. |

The knowledge behind them lives on the website and is generated from the product, so it never goes stale:

- https://billstrato.com/llms.txt and https://billstrato.com/llms-full.txt
- https://billstrato.com/docs/agents.md (the workflow)
- https://billstrato.com/atlas.json (events, states, error codes, provider limits)
- https://billstrato.com/openapi.json

And the MCP server: [`@billstrato/mcp`](../mcp) (`npx -y @billstrato/mcp`).

## Install in one line

```bash
# Claude Code: skill + MCP server
mkdir -p .claude/skills && cp -r billstrato-agent-kit/.claude/skills/billstrato .claude/skills/
claude mcp add billstrato -e BILLSTRATO_SECRET_KEY=sk_test_… -- npx -y @billstrato/mcp
```

MIT licensed.
