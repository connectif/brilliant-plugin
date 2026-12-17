# Brilliant plugin

A plugin for [Brilliant](https://getbrilliant.ai), the AI shopping assistant for Shopify stores by Connectif. It lets a merchant manage their store assistant from an AI client: it adds one remote MCP server and five skills for common merchant jobs.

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
- **Claude, ChatGPT and Codex:** install Brilliant from the plugin directory of your client.
- **Any MCP client:** add the server URL above, and copy `skills/` into the skills folder of your client.
- **MCP Registry:** published as `io.github.connectif/brilliant` (see `server.json`).

The repository root holds `plugin.json` and `mcp.json` in the Agent Plugins format, and `.claude-plugin/` and `.mcp.json` for Claude.

## What it reaches

Only the stores your Brilliant account can access. It reads the account and plan limits, shopper chats (messages are masked), questions, knowledge, analytics, widget design and help center articles. It changes a store only when you approve the exact change, and only if your connection allows writes: add knowledge texts, update features, design and behavior. With a read-only connection it tells you what to change in the Brilliant backoffice.

The plugin installs and runs nothing on your computer: the skills are instructions in Markdown, and every request goes to the MCP server above. A connection lasts at most 90 days, and you approve each one on a Brilliant page.

## Privacy, support and security

- Help: https://support.connectif.ai/hc/en-us/articles/24049615261596-Frequently-Asked-Questions-about-Brilliant-FAQs
- Privacy policy: https://getbrilliant.ai/privacy-policy/
- Terms of service: https://getbrilliant.ai/terms-of-service/
- Support: https://getbrilliant.ai/contact/
- Security reports: see [SECURITY.md](SECURITY.md)

## License

MIT, see [LICENSE](LICENSE).
