# Tooloy for Claude

Current AI prices and usage-limit resets for Claude, from [Tooloy](https://tooloy.com)'s free public service. The plugin includes two skills and a read-only MCP server. No account is needed.

## What you can ask

- "Which subscriptions at $20 a month or less include GPT-6?"
- "I use 20M input, 900M cached and 5M output tokens a month on Claude Opus. Is the API or a subscription cheaper?"
- "Did Codex reset its limits today?"
- "List every Claude reset since October, with sources."

## Skills

| Skill | What it does |
| --- | --- |
| compare-ai-pricing | Compares AI subscriptions and model APIs, and estimates monthly cost |
| ai-usage-resets | Shows when vendors reset usage limits for everyone, with source posts |

## Tools

| Tool | What it does |
| --- | --- |
| `compare_ai_pricing` | Compare AI subscriptions and model APIs by model, provider or budget |
| `estimate_ai_cost` | Estimate what a monthly token volume costs on APIs and subscriptions |
| `get_reset_status` | Show the latest usage-limit reset for Codex, Claude, Grok, Antigravity and MiniMax Code |
| `list_reset_events` | List past resets, each with its source post |

## Data and privacy

Claude sends only the filters it needs, such as a model name or a token count. The service cannot see your account, your remaining quota or your personal reset time. See the [privacy policy](https://tooloy.com/privacy-policy).

- Prices are US list prices in USD, each with its official source and the date it was checked. See them on [AI pricing](https://tooloy.com/compare/ai-pricing), or use the [open dataset](https://github.com/TooloyHQ/ai-pricing).
- Resets are vendor announcements, each linked to the original post.

See the [documentation](https://tooloy.com/docs/mcp) for more about the server.

## License

[MIT](LICENSE)
