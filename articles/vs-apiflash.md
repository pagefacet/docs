# PageFacet vs ApiFlash — Bundled Capture & Tokens vs Image-Only Lambda Plans

Originally published at <https://pagefacet.dev/vs/apiflash> on 2026-12-29 by Kai.

## Summary

This comparison evaluates ApiFlash and PageFacet across monthly plans, effective cost per 1,000 captures, caching, managed proxies, and output scope as verified on December 29, 2026. ApiFlash runs Chrome on AWS Lambda with monthly subscriptions: Free ($0 for 100 screenshots/month, no card required), Lite ($7/1K), Medium ($35/10K = $3.50/1K), Large ($180/100K = $1.80/1K), and Custom Enterprise (HTTP 402 at plan limit). Capturing both desktop and mobile requires two calls (2× credits). ApiFlash offers customizable cache TTL up to 30 days (24h default, cached calls excluded from quota), direct AWS S3 export across all plans, and Enterprise-only managed proxies.

PageFacet uses zero-monthly-fee non-expiring USD wallet credits ($10/$25/$50/$150, 0% bonus, $1.00 = 10,000 credits) plus a $0.30 cardless non-expiring trial. Each call returns signed WebP screenshot URLs bundled with clean Markdown, metadata, and ComputedDesign tokens ($3.00/1K single, $5.00/1K dual PC+H5), alongside $0.50/1K Reader Markdown and DNS/TLS site checks, self-serve opt-in managed residential stealth (+$6.00/1K delivered page), and Hosted Streamable HTTP MCP. At 100K/mo image-only single captures, ApiFlash Large reaches $1.80/1K; below ~50K/mo, on bursty traffic, or when Markdown and design tokens are needed, PageFacet removes idle subscription waste.

## Key points and data

- Pricing snapshot verified: `2026-12-29`.
- ApiFlash monthly plans: Free `100/mo`, Lite `$7.00/1K`, Medium `$3.50/1K`, Large `$1.80/1K` (S3 export, `30`-day max `ttl`, Enterprise proxies).
- PageFacet PAYG v1.2: `$3.00/1K` single / `$5.00/1K` dual PC+H5 with Markdown + ComputedDesign tokens, self-serve stealth `+$6.00/1K`, `$0` failures and 24h cache hits.

## Read the full article

[PageFacet vs ApiFlash on PageFacet →](https://pagefacet.dev/vs/apiflash)
