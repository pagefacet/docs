> **This is the official PageFacet documentation and public specification repository.** The PageFacet service backend is closed source; this repository hosts public documentation, specs, comparison summaries, and release notes.

# PageFacet: Website Screenshot, Clean Markdown & ComputedDesign Tokens API + Hosted MCP

[PageFacet](https://pagefacet.dev) is a public web rendering and document extraction API built on a non-expiring Direct USD Wallet PAYG model (pricing v1.2, `$1.00 = 10,000` credits) and accountless `x402` Base Mainnet USDC payments. One API call returns desktop (`1440x900`) and mobile (`390x844`) screenshots, clean Markdown, page metadata, ComputedDesign tokens, site reachability verdicts, and an itemized USD execution receipt.

## Core Capabilities

- **Clean Markdown Extraction (`POST /v1/markdown`)**: Reader mode at `$0.50/1K` (`5 cr`) or headless Browser mode at `$1.50/1K` (`15 cr`), returning clean Markdown, plain text, Open Graph metadata, grouped links, SHA-256 content digest, and verdict.
- **Screenshot + Markdown + ComputedDesign (`POST /v1/screenshot`)**: Single viewport at `$3.00/1K` (`30 cr`) or dual PC+H5 at `$5.00/1K` (`50 cr`), optional full-page capture (`+$1.00/1K/vp`, up to `16,000px`), plus extracted theme, semantic colors, typography, border radii, and layout structure.
- **Browser-Free Site Check (`POST /v1/site/check`)**: DNS records, TLS certificate health, redirect chain, HTTP status, and honest site verdict (`live`, `moved`, `parked`, `blocked`, `error_page`, `unreachable`) at `$0.50/1K` (`5 cr`).
- **Multi-Page Site Dossier (`POST /v1/site/dossier`)**: Basic depth (4 qualified direct pages, `$16.00/1K` / `160 cr`) or Deep depth (up to 10 qualified pages, `$5.00/1K/page` / `50 cr/page`, paid accounts).
- **Predictable Billing Protections**: `$0` on all business failures (including target `404`/`500`, timeouts, empty shells, and blocks), `$0` on eligible 24h public cache hits, hard `cost_budget` / `max_credits` per-request caps, and `14`-day full refunds on unused zero-activity wallet packs.
- **AI Agent Native**: Hosted Streamable HTTP MCP at `https://mcp.pagefacet.dev/mcp` (5 tools), OpenAPI 3.1 spec, `llms.txt`, and `x402` Base Mainnet USDC sync payments.

## Key Pages

| Resource | URL |
| --- | --- |
| Homepage | <https://pagefacet.dev> |
| API Documentation | <https://pagefacet.dev/docs> |
| Pricing (v1.2 PAYG) | <https://pagefacet.dev/pricing> |
| Free Web Tools | <https://pagefacet.dev/tools> |
| OpenAPI 3.1 Spec | <https://pagefacet.dev/openapi.json> |
| LLM Discovery Index | <https://pagefacet.dev/llms.txt> |
| RSS 2.0 Feed | <https://pagefacet.dev/rss.xml> |
| Hosted MCP Endpoint | `https://mcp.pagefacet.dev/mcp` |
| x402 Discovery | <https://pagefacet.dev/.well-known/x402.json> |
| Support Contact | `support@pagefacet.dev` |

## Documentation & Specifications in This Repo

- [REST API Reference](docs/api.md)
- [Hosted & Local MCP Setup Guide](docs/mcp.md)
- [x402 Base Mainnet USDC Payments](docs/x402.md)
- [Capture, Billing & Privacy Methodology](docs/methodology.md)
- [OpenAPI 3.1 Specification](openapi.json)
- [MCP Server Card](mcp/server-card.json)
- [Release Changelog](CHANGELOG.md)

## Official SDKs & Integrations

- [pagefacet/pagefacet-mcp](https://github.com/pagefacet/pagefacet-mcp) — Stdio MCP server, CLI, and Agent Skills (MIT) · `npx -y pagefacet-mcp` ([npm](https://www.npmjs.com/package/pagefacet-mcp))
- [pagefacet/pagefacet-go](https://github.com/pagefacet/pagefacet-go) — Zero-dependency Go SDK (MIT)
- [pagefacet/pagefacet-python](https://github.com/pagefacet/pagefacet-python) — Sync & async Python SDK + Colab notebook (MIT) · `pip install pagefacet` ([PyPI](https://pypi.org/project/pagefacet/))
- [pagefacet/pagefacet-js](https://github.com/pagefacet/pagefacet-js) — Zero-dependency TypeScript/JavaScript SDK (MIT) · `npm install pagefacet` ([npm](https://www.npmjs.com/package/pagefacet)) · `deno add jsr:@pagefacet/pagefacet` ([JSR](https://jsr.io/@pagefacet/pagefacet))
- [pagefacet/n8n-nodes-pagefacet](https://github.com/pagefacet/n8n-nodes-pagefacet) — n8n community node + workflows (MIT) · `n8n-nodes-pagefacet` ([npm](https://www.npmjs.com/package/n8n-nodes-pagefacet))
- [pagefacet/apify-pagefacet-scraper](https://github.com/pagefacet/apify-pagefacet-scraper) — Apify Pay-Per-Event Actor for screenshots, Markdown, ComputedDesign tokens, and site checks
- [pagefacet/dify-plugin-pagefacet](https://github.com/pagefacet/dify-plugin-pagefacet) — Dify tool plugin (5 read-only tools, MIT)

## Directories & Marketplaces

- **Official MCP Registry**: `io.github.pagefacet/pagefacet-mcp`
- **Glama**: <https://glama.ai/mcp/servers/pagefacet/pagefacet-mcp>
- **RapidAPI**: <https://rapidapi.com/qizhengjiang/api/pagefacet-screenshot-markdown-design-tokens-api2>

## Comparison Summaries

Concise summaries of PageFacet comparison pages, each linking to the canonical comparison on `pagefacet.dev`.

<!-- articles:start -->
- [PageFacet vs Firecrawl](articles/vs-firecrawl.md) — Non-expiring PAYG vs monthly subscriptions ([full comparison](https://pagefacet.dev/vs/firecrawl))
- [PageFacet vs ScreenshotOne](articles/vs-screenshotone.md) — `$3/1K` single & `$5/1K` dual screenshots with ComputedDesign ([full comparison](https://pagefacet.dev/vs/screenshotone))
- [PageFacet vs Urlbox](articles/vs-urlbox.md) — Flat PAYG rendering with hard budget caps ([full comparison](https://pagefacet.dev/vs/urlbox))
- [PageFacet vs Jina Reader](articles/vs-jina-reader.md) — Flat per-URL Markdown, screenshots, and design tokens ([full comparison](https://pagefacet.dev/vs/jina-reader))
- [PageFacet vs Browserless](articles/vs-browserless.md) — Flat per-call capture vs monthly browser units ([full comparison](https://pagefacet.dev/vs/browserless))
- [PageFacet vs Apify](articles/vs-apify.md) — Flat per-call rates vs cloud Actor compute ([full comparison](https://pagefacet.dev/vs/apify))
- [PageFacet vs Cloudflare Browser Rendering](articles/vs-cloudflare-browser-rendering.md) — Turnkey capture API vs Workers browser compute ([full comparison](https://pagefacet.dev/vs/cloudflare-browser-rendering))
- [Screenshot API vs Self-Hosted Headless Chrome](articles/guide-screenshot-api-vs-headless-chrome.md) — Total cost and operational surface ([full guide](https://pagefacet.dev/guides/screenshot-api-vs-headless-chrome))
- [URL to Markdown for RAG & AI Agents](articles/guide-url-to-markdown-for-rag-agents.md) — Clean extraction, verdicts, SHA-256 dedup, and budget caps ([full guide](https://pagefacet.dev/guides/url-to-markdown-for-rag-agents))
- [PageFacet vs Microlink](articles/vs-microlink.md) — Non-expiring PAYG vs shared monthly quotas ([full comparison](https://pagefacet.dev/vs/microlink))
- [PageFacet vs ApiFlash](articles/vs-apiflash.md) — Bundled capture & tokens vs image-only Lambda plans ([full comparison](https://pagefacet.dev/vs/apiflash))
- [Extract Website Design Tokens Programmatically](articles/guide-extract-website-design-tokens-programmatically.md) — Computed fonts, palettes, radii, and screenshots in one call ([full guide](https://pagefacet.dev/guides/extract-website-design-tokens-programmatically))
- [MCP Web Browsing Tools with Hard Cost Budgets](articles/guide-mcp-web-browsing-tools-cost-budget.md) — Hosted Streamable HTTP MCP with per-call USD caps ([full guide](https://pagefacet.dev/guides/mcp-web-browsing-tools-cost-budget))
- [PageFacet vs ScrapingBee](articles/vs-scrapingbee.md) — Flat non-expiring PAYG vs credit multipliers ([full comparison](https://pagefacet.dev/vs/scrapingbee))
- [PageFacet vs Self-Hosted Playwright](articles/vs-playwright.md) — Managed API vs fleet operations ([full comparison](https://pagefacet.dev/vs/playwright))
- [Website Screenshot & Markdown API Pricing Benchmark (2026)](articles/guide-website-screenshot-api-pricing-2026.md) — Normalized 11-provider pricing table ([full guide](https://pagefacet.dev/guides/website-screenshot-api-pricing-2026))
- [Detect Parked Domains, Redirects & Bot Blocks](articles/guide-detect-parked-domains-and-bot-blocks-via-api.md) — Browser-free `/v1/site/check` preflight ([full guide](https://pagefacet.dev/guides/detect-parked-domains-and-bot-blocks-via-api))
<!-- articles:end -->

## 中文说明

**PageFacet 是公开网页截图、干净 Markdown 提取、ComputedDesign 设计令牌与站点诊断 API 及托管 MCP 服务。** 采用永不过期的美元钱包按量计费（`$1 = 10,000 credits`），提供 `$0.50/1K` Reader Markdown 与站点体检、`$3.00/1K` 单视口及 `$5.00/1K` PC+H5 双端截图与设计数据提取、全部业务失败与 24 小时缓存命中 `$0` 计费、请求级 `cost_budget` 预算硬上限以及 Base 主网 `x402` USDC 按次结算。

## License

Documentation and text in this repository are licensed under [CC BY 4.0](LICENSE); please attribute and link back to <https://pagefacet.dev>. The PageFacet service backend is closed source and is excluded from this license.
