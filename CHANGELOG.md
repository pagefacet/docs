# Changelog

User-facing product, API, MCP, and pricing updates for [PageFacet](https://pagefacet.dev). Dates are in UTC+8.

<!-- changelog:start -->
## 2026-12-29

- Published `pagefacet/dify-plugin-pagefacet` (`v0.1.0`, MIT, 5 read-only tools) and submitted Marketplace PR `langgenius/dify-plugins#4615`.
- Expanded `pagefacet.dev` with 3 vendor comparisons (`/vs/browserless`, `/vs/apify`, `/vs/cloudflare-browser-rendering`) and 2 engineering guides (`/guides/screenshot-api-vs-headless-chrome`, `/guides/url-to-markdown-for-rag-agents`), synced canonical summaries under `articles/`.
- Listed `pagefacet/apify-pagefacet-scraper`, Official MCP Registry (`io.github.pagefacet/pagefacet-mcp`), Glama listing & badges, and RapidAPI hub listing.
- Added 2 vendor comparisons (`/vs/microlink`, `/vs/apiflash`) and 2 engineering guides (`/guides/extract-website-design-tokens-programmatically`, `/guides/mcp-web-browsing-tools-cost-budget`), synced canonical summaries under `articles/`.
- Hardened `pagefacet/pagefacet-mcp` container build (multi-stage `npm ci`, non-root `USER node`) and added `SECURITY.md`.
- Shipped official RSS 2.0 feed (`https://pagefacet.dev/rss.xml`), 2 vendor comparisons (`/vs/scrapingbee`, `/vs/playwright`), and 2 engineering guides (`/guides/website-screenshot-api-pricing-2026`, `/guides/detect-parked-domains-and-bot-blocks-via-api`), synced canonical summaries under `articles/`.
- Fixed `pagefacet/pagefacet-js` relative `.ts` imports (`rewriteRelativeImportExtensions`) for strict Deno/JSR publishing compatibility.

## 2026-12-28

- Published official open-source documentation, OpenAPI 3.1 spec, MCP Server Card, stdio MCP server (`pagefacet-mcp`), Go/Python/TypeScript SDKs, and n8n community node under `github.com/pagefacet`.
- Improved artifact streaming latency, singleflight coalescing on public URL requests, and inline hydration for Site Dossier responses.

## 2026-12-27

- Launched PageFacet pricing v1.2 Clean USD-Wallet PAYG (`$1.00 = 10,000` non-expiring credits, zero-bonus packs at `$10`/`$25`/`$50`/`$150`, `$0.30` one-time non-expiring Free Trial with `3,000` credits).
- Added primary per-request `cost_budget` USD cap alongside `max_credits` integer alias and structured v1.2 `ExecutionReceipt` breakdown on every API and MCP response.
- Updated `x402` Base Mainnet USDC direct sync pricing (`$0.0020` Reader/Site Check, `$0.0030` Browser Markdown, `$0.0045` Single Screenshot, `$0.0065` Dual Screenshot, `+$0.0010/vp` full-page) and `$1.00 USDC` (`10,000`-credit) prepaid top-up endpoint (`POST /v1/x402/topup`).
- Published public vendor comparison pages (`/vs/firecrawl`, `/vs/screenshotone`, `/vs/urlbox`, `/vs/jina-reader`) and role-based contact addresses (`support@pagefacet.dev`, `security@pagefacet.dev`, `privacy@pagefacet.dev`, `legal@pagefacet.dev`).

## 2026-12-26

- Released the PageFacet v1 REST API gateway (`POST /v1/markdown`, `POST /v1/screenshot`, `POST /v1/site/check`, `POST /v1/site/dossier`, `GET /v1/jobs/{id}`, `GET /v1/account`, `GET /v1/artifacts/{sha}`), 24-hour public hot cache, and Hosted Streamable HTTP MCP server (`https://mcp.pagefacet.dev/mcp`).
- Launched 5 no-signup free web tools under `https://pagefacet.dev/tools`: Website Screenshot, URL to Markdown, Website Fonts Inspector, Website Color Palette Extractor, and Parked Domain Checker.
- Added developer console, API key management (`pgf_` prefix), and interactive API playground.
<!-- changelog:end -->
<!-- synced-through: #1 -->
