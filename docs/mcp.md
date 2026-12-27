# PageFacet MCP Server Guide

PageFacet exposes all 5 production capture and diagnostics tools over both **Hosted Streamable HTTP MCP** (`https://mcp.pagefacet.dev/mcp`) and the official open-source **stdio MCP server** ([`pagefacet/pagefacet-mcp`](https://github.com/pagefacet/pagefacet-mcp)).

- Hosted MCP URL: `https://mcp.pagefacet.dev/mcp`
- Reverse-DNS Server Name: `dev.pagefacet`
- Official MCP Registry ID: `io.github.pagefacet/pagefacet-mcp`
- MCP Server Card: [mcp/server-card.json](../mcp/server-card.json) · Live: <https://pagefacet.dev/.well-known/mcp.json>

## Available Tools

| Tool Name | Underlying Endpoint | Base Rate (v1.2) | Summary |
| --- | --- | --- | --- |
| `pagefacet_markdown` | `POST /v1/markdown` | `$0.50/1K` Reader · `$1.50/1K` Browser | Clean Markdown, plain text, Open Graph metadata, grouped links, SHA-256 hash, verdict, and receipt |
| `pagefacet_screenshot` | `POST /v1/screenshot` | `$3.00/1K` single · `$5.00/1K` dual | Desktop (`1440x900`) / mobile (`390x844`) screenshots, Markdown, metadata, and ComputedDesign tokens |
| `pagefacet_site_check` | `POST /v1/site/check` | `$0.50/1K` (`5 cr`) | Browser-free DNS, TLS certificate health, redirect chain, HTTP status, and honest site verdict |
| `pagefacet_site_dossier` | `POST /v1/site/dossier` | `$16.00/1K` Basic · `$5.00/1K/page` Deep | Multi-page dossier with cleaned Markdown, full-page screenshots, ComputedDesign, and verified public facts |
| `pagefacet_account` | `GET /v1/account` | `$0` | Authenticated tier, spendable/reserved balance, lane concurrency, RPM, trial quotas, and daily stats |

All 5 tools are read-only (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`). Eligible 24h cache hits and all business failures bill `$0`.

## Hosted Streamable HTTP Configuration

### Claude Desktop / Cursor / Windsurf

```json
{
  "mcpServers": {
    "pagefacet": {
      "url": "https://mcp.pagefacet.dev/mcp",
      "headers": {
        "Authorization": "Bearer ${PAGEFACET_API_KEY}"
      }
    }
  }
}
```

### OpenAI Codex (`~/.codex/config.toml`)

```toml
[mcp_servers.pagefacet]
url = "https://mcp.pagefacet.dev/mcp"
bearer_token_env_var = "PAGEFACET_API_KEY"
```

## Local Stdio MCP Server (`pagefacet/pagefacet-mcp`)

For clients that require a local stdio MCP server or CLI, run [`pagefacet/pagefacet-mcp`](https://github.com/pagefacet/pagefacet-mcp):

```json
{
  "mcpServers": {
    "pagefacet": {
      "command": "npx",
      "args": ["-y", "github:pagefacet/pagefacet-mcp"],
      "env": {
        "PAGEFACET_API_KEY": "pgf_your_api_key"
      }
    }
  }
}
```

## Budget Safety Tips for Agents

- Pass `cost_budget` (USD string/number) or `max_credits` (integer) on every capture tool call to enforce a hard spend ceiling.
- Keep `fresh: false` (default) to leverage `$0` 24-hour shared cache hits on public URLs.
- Use `pagefacet_site_check` (`5 cr`) before launching a browser render when validating unknown or potentially parked domains.
