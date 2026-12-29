# PageFacet vs Self-Hosted Playwright — Managed API vs Fleet Operations

Originally published at <https://pagefacet.dev/vs/playwright> on 2026-12-29 by Kai.

## Summary

This comparison evaluates self-hosted Playwright (Apache 2.0, $0 license) against PageFacet for capturing public URLs as verified on December 29, 2026. Running Playwright as a production capture service requires managing 300–900 MB of RAM per active tab, idle failover nodes, Chromium security upgrades, CJK/emoji font packs, SSRF isolation (blocking RFC1918, loopback, link-local, and cloud metadata IPs), object storage with HMAC-signed URLs, normalized cache keys, and custom DOM extraction scripts for Markdown, fonts, colors, and verdicts.

PageFacet handles those operational layers behind one stateless HTTP call or Hosted Streamable HTTP MCP request (`https://mcp.pagefacet.dev/mcp`) with zero monthly base fee ($10/$25/$50/$150 non-expiring wallet packs; $0.30 cardless non-expiring trial). Single calls return signed desktop (1440×900) and mobile (390×844) WebP screenshots, clean Markdown, metadata, ComputedDesign tokens, and site verdicts ($3.00/1K single, $5.00/1K dual PC+H5, $0.50/1K Reader MD / Site Check). Self-hosted Playwright remains the right fit for authenticated multi-step logins, interactive form flows, CI end-to-end tests, and VPN-only intranet targets.

## Key points and data

- Self-hosted Playwright footprint: `300–900 MB` RAM per active tab plus patching, SSRF hardening, storage/TTL, and extraction code.
- PageFacet PAYG v1.2: zero monthly fee, `$0.50/1K` Reader MD / Site Check, `$3.00/1K` single / `$5.00/1K` dual screenshots, `$0` failures and 24h public cache hits.
- Fit boundary: public read-only capture → PageFacet; logins, multi-step clicks, and private intranet E2E → self-hosted Playwright.

## Read the full article

[PageFacet vs Self-Hosted Playwright on PageFacet →](https://pagefacet.dev/vs/playwright)
