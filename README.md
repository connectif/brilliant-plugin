# Brilliant plugin

A plugin for [Brilliant](https://connectif.ai), the AI shopping assistant for Shopify stores by Connectif. It lets a merchant manage their store assistant from an AI client: it adds one remote MCP server and five skills for common merchant jobs.

## Skills

| Skill | What it does |
| --- | --- |
| `improve-knowledge` | Finds the questions shoppers ask that the store knowledge cannot answer and drafts the texts to add. |
| `product-questions` | Reports which products shoppers ask about most and what they ask. |
| `analytics-report` | Short metrics report compared with the previous period. |
| `adoption-advice` | Evidence-based actions to get more shoppers to use the assistant. |
| `match-brand` | Restyles the widget to the store brand, checking contrast. |

Skills follow the [Agent Skills](https://agentskills.io) standard and work in any client that supports it. They answer in the language of the merchant.

## MCP server

`https://brilliant-mcp.connectif.cloud/mcp` (Streamable HTTP). You sign in with your Brilliant account through OAuth the first time a tool is used. No API keys or environment variables are needed.

## Install

- **Claude Code:** `/plugin marketplace add connectif/brilliant-plugin` then `/plugin install brilliant@brilliant`.
- **Claude.ai and Cowork:** install Brilliant from the Anthropic plugin directory (TODO: link once listed).
- **ChatGPT and Codex:** install Brilliant from the OpenAI plugin directory (TODO: link once listed). The repository root holds `plugin.json` and `mcp.json` in the Agent Plugins format.
- **Any MCP client:** add the server URL above, and copy `skills/` into the skills folder of your client.
- **MCP Registry:** published as `io.github.connectif/brilliant` (see `server.json`).

## What it reaches

Only the stores your Brilliant account can access. It reads the account and plan limits, shopper chats (messages are masked), questions, knowledge, analytics, widget design and help center articles. It changes a store only when you approve the exact change, and only if your connection allows writes: add knowledge texts, update features, design and behavior. With a read-only connection it tells you what to change in the Brilliant backoffice.

## Privacy and support

- Privacy policy: https://getbrilliant.ai/privacy-policy/
- Terms of service: https://getbrilliant.ai/terms-of-service/
- Support: https://getbrilliant.ai/contact/

## License

MIT, see [LICENSE](LICENSE).
