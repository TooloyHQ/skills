# Tooloy skills

Agent skills that give your AI assistant current AI prices and usage-limit resets. They follow the [Agent Skills](https://agentskills.io) format and read [Tooloy](https://tooloy.com)'s free public service. No account or API key is needed.

| Skill | Ask it |
| --- | --- |
| [compare-ai-pricing](skills/compare-ai-pricing/SKILL.md) | "Which subscriptions at $20 a month or less include GPT-6?"<br>"I use 20M input, 900M cached and 5M output tokens a month on Claude Opus. Is the API or a subscription cheaper?" |
| [ai-usage-resets](skills/ai-usage-resets/SKILL.md) | "Did Codex reset its limits today?"<br>"List every Claude reset since October, with sources." |

## Install

```bash
npx skills add TooloyHQ/skills
```

Add `--skill compare-ai-pricing` or `--skill ai-usage-resets` to install only one. You can also copy a folder from `skills/` into your agent's skills directory.

## How it works

Each skill is a single Markdown file with no scripts. It tells your assistant to use the Tooloy MCP server if you have [connected it](https://tooloy.com/docs/mcp), or to call the same address over HTTP if you have not.

Your assistant sends only the filters it needs, such as a model name or a token count. The service cannot see your account, your remaining quota or your personal reset time.

## Data

- Prices are US list prices in USD, each with its official source and the date it was checked. See them on [AI pricing](https://tooloy.com/compare/ai-pricing), or use the open dataset [TooloyHQ/ai-pricing](https://github.com/TooloyHQ/ai-pricing).
- Resets are vendor announcements, each linked to the original post.

Found a wrong price or a missing reset? Open an issue.

## License

[MIT](LICENSE)
