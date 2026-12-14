# LLM Cost Audit

Monthly list-price cost of an LLM workload and the change from switching models, plus a savings audit of an AI usage or billing export. Live spend, forecasts, anomalies and budgets across your providers are on the paid plan.

A remote MCP server (streamable HTTP) run by Tensorust LLC, listed in the official MCP Registry as `com.tensorust/llm-cost-audit`. Nothing to install.

## Connect

Any MCP client (Claude, ChatGPT developer mode, Cursor, VS Code, Windsurf):

```json
{
  "mcpServers": {
    "tensorust-llm-cost-audit": {
      "type": "http",
      "url": "https://spend.tensorust.com/mcp"
    }
  }
}
```

Antigravity: `agy plugin install https://github.com/tensorust-ai/llm-cost-audit-mcp`

Gemini CLI: `gemini extensions install https://github.com/tensorust-ai/llm-cost-audit-mcp`

Claude Code: `claude mcp add --transport http tensorust-llm-cost-audit https://spend.tensorust.com/mcp`

## Try asking

- What will 100k calls a month on gpt-4o cost?
- How much would switching to gpt-4o-mini save?
- Audit this OpenAI usage export

## Free and paid

Free answers are previews. Full results need a Tensorust key: sign in with OAuth at `https://spend.tensorust.com/mcp/oauth`, or send `Authorization: Bearer <key>`. Plans: https://spend.tensorust.com/checkout?plan=team&interval=month&channel=github

## License

The configuration files in this repository are MIT licensed. The hosted service is provided by Tensorust LLC under its terms at https://tensorust.com.
