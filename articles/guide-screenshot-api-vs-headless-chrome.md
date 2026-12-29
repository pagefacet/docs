# Screenshot API vs Self-Hosted Headless Chrome: Total Cost & Architecture

Originally published at <https://pagefacet.dev/guides/screenshot-api-vs-headless-chrome> on 2026-12-29 by Kai.

## Summary

Comparing a managed screenshot API against self-hosted Playwright or Puppeteer requires accounting for full operational surface area beyond raw VPS compute. Each active headless Chromium tab consumes 300–900 MB of RAM during rendering, making burst concurrency the primary cost driver. Teams operating their own fleet manage idle capacity, Chromium security patching, CJK and webfont fallback packs, SSRF isolation (blocking loopback, link-local, RFC1918, IPv6-mapped, and metadata IPs), object storage lifecycle and HMAC-signed URLs, cache key normalization, and multi-facet DOM extraction.

For low-to-moderate or bursty capture volume (under roughly 50K–100K renders per month), a flat non-expiring PAYG API ($3.00/1K single viewport, $5.00/1K dual desktop 1440×900 + mobile 390×844, $0 business failures, $0 eligible 24-hour public cache hits) removes idle server overhead and consolidates screenshots, clean Markdown, metadata, and ComputedDesign tokens into one call. Self-hosted Playwright or Puppeteer remains the better fit for authenticated multi-step end-to-end browser testing, private intranet apps, and continuous 24/7 rendering queues.

## Key points and data

- Typical Chromium memory footprint: `300–900 MB` RAM per active tab.
- Six recurring operational components: memory/burst scaling, patching/fonts, SSRF/network isolation, artifact hosting/TTL, caching/deduplication, and multi-facet DOM extraction.
- Managed flat PAYG rates (PageFacet v1.2): `$3.00/1K` single, `$5.00/1K` dual PC+H5, `+$1.00/1K/vp` full-page (max `16,000px`), `$0` failures and 24h public cache hits.

## Read the full article

[Screenshot API vs Self-Hosted Headless Chrome on PageFacet →](https://pagefacet.dev/guides/screenshot-api-vs-headless-chrome)
