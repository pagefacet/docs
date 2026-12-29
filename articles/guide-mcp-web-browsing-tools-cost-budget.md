# MCP Web Browsing Tools with Hard Cost Budgets for Claude Code, Cursor & Codex

Originally published at <https://pagefacet.dev/guides/mcp-web-browsing-tools-cost-budget> on 2026-12-29 by Kai.

## Summary

Giving coding agents a local headless browser consumes gigabytes of RAM, breaks across containers, and risks runaway retries on failing URLs. This guide walks through connecting PageFacet Hosted Streamable HTTP MCP (`https://mcp.pagefacet.dev/mcp`, server name `dev.pagefacet`) across Claude Code, Cursor, and Codex with zero local Chromium binaries and strict per-request budget ceilings.

All five tools carry read-only annotations: `pagefacet_site_check` ($0.50/1K), `pagefacet_markdown` ($0.50/1K Reader, $1.50/1K Browser), `pagefacet_screenshot` ($3.00/1K single, $5.00/1K dual PC+H5), `pagefacet_site_dossier` ($16.00/1K Basic, $5.00/1K/page Deep), and `pagefacet_account` ($0). Every capture tool accepts `cost_budget` (USD) or `max_credits`; over-budget calls stop pre-flight with HTTP `422 budget_exceeded` at $0, and every response includes `charged_usd`, `cache_hit`, `released_usd`, and `stop_reason` in its execution receipt. Local stdio (`pagefacet/pagefacet-mcp`) and Dify (`pagefacet/dify-plugin-pagefacet`) options expose the same five tools.

## Key points and data

- Endpoint: `https://mcp.pagefacet.dev/mcp` (Streamable HTTP, `Authorization: Bearer $PAGEFACET_API_KEY`).
- Five read-only tools: `pagefacet_site_check`, `pagefacet_markdown`, `pagefacet_screenshot`, `pagefacet_site_dossier`, `pagefacet_account`.
- Hard pre-flight cap: `cost_budget` (USD) or `max_credits` → HTTP `422 budget_exceeded` at `$0`.
- Companion integrations: `pagefacet/pagefacet-mcp` (`io.github.pagefacet/pagefacet-mcp`) and `pagefacet/dify-plugin-pagefacet` (`v0.1.0`, MIT).

## Read the full article

[MCP Web Browsing Tools with Hard Cost Budgets on PageFacet →](https://pagefacet.dev/guides/mcp-web-browsing-tools-cost-budget)
