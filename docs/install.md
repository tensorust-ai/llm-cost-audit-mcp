# Install LLM Cost Audit

One click adds the hosted LLM Cost Audit MCP server (streamable HTTP, `https://spend.tensorust.com/mcp`) to your editor. Nothing to install or run locally.

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en-US/install-mcp?name=tensorust-llm-cost-audit&config=eyJ1cmwiOiJodHRwczovL3NwZW5kLnRlbnNvcnVzdC5jb20vbWNwIn0%3D)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=tensorust-llm-cost-audit&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fspend.tensorust.com%2Fmcp%22%7D)
[![Install in VS Code Insiders](https://img.shields.io/badge/VS_Code_Insiders-Install_Server-24bfa5?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=tensorust-llm-cost-audit&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fspend.tensorust.com%2Fmcp%22%7D&quality=insiders)

Signed-in edition (your client opens Tensorust sign-in on first use, and your plan's full results come back with no key to paste):

[![Add to Cursor (signed in)](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en-US/install-mcp?name=tensorust-llm-cost-audit&config=eyJ1cmwiOiJodHRwczovL3NwZW5kLnRlbnNvcnVzdC5jb20vbWNwL29hdXRoIn0%3D)
[![Install in VS Code (signed in)](https://img.shields.io/badge/VS_Code-Install_Signed_In-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=tensorust-llm-cost-audit&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fspend.tensorust.com%2Fmcp%2Foauth%22%7D)

## Other clients

**Claude Code**

```sh
claude mcp add --transport http tensorust-llm-cost-audit https://spend.tensorust.com/mcp
```

**Zed** (`settings.json`)

```json
{ "context_servers": { "tensorust-llm-cost-audit": { "url": "https://spend.tensorust.com/mcp" } } }
```

**Windsurf / Devin Desktop** (`~/.codeium/windsurf/mcp_config.json`)

```json
{ "mcpServers": { "tensorust-llm-cost-audit": { "serverUrl": "https://spend.tensorust.com/mcp" } } }
```

**JetBrains AI Assistant** (Settings > Tools > AI Assistant > Model Context Protocol > Add, "As JSON")

```json
{ "mcpServers": { "tensorust-llm-cost-audit": { "url": "https://spend.tensorust.com/mcp" } } }
```

**Continue** (`config.yaml`)

```yaml
mcpServers:
  - name: tensorust-llm-cost-audit
    type: streamable-http
    url: https://spend.tensorust.com/mcp
```

**Goose**

```sh
goose session --with-streamable-http-extension "https://spend.tensorust.com/mcp"
```

## Plans

Free answers are previews. Full results need a Tensorust plan:
[Cursor users](https://spend.tensorust.com/checkout?plan=team&interval=month&channel=cursor) · [VS Code users](https://spend.tensorust.com/checkout?plan=team&interval=month&channel=vscode) · [Zed users](https://spend.tensorust.com/checkout?plan=team&interval=month&channel=zed) · [JetBrains users](https://spend.tensorust.com/checkout?plan=team&interval=month&channel=jetbrains) · [Windsurf users](https://spend.tensorust.com/checkout?plan=team&interval=month&channel=windsurf) · [Continue users](https://spend.tensorust.com/checkout?plan=team&interval=month&channel=continue) · [Goose users](https://spend.tensorust.com/checkout?plan=team&interval=month&channel=goose)
