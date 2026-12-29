# PageFacet vs Cloudflare Browser Rendering — Turnkey API vs Worker Compute

Originally published at <https://pagefacet.dev/vs/cloudflare-browser-rendering> on 2026-12-29 by Kai.

## Summary

This comparison evaluates Cloudflare Browser Rendering (Browser Run) and PageFacet across compute pricing, caching, extraction scope, and agent protocols as verified on December 29, 2026. Cloudflare Browser Rendering provides headless Chrome on Cloudflare Workers with a Workers Free tier (10 min/day, 3 concurrent browsers) and Workers Paid ($5/month base including 10 browser hours/month and 10 concurrent browsers, $0.09/hr overage). Stateful Browser Sessions add $2.00/month per extra concurrent browser, and teams supply their own R2/KV caching, signed URL delivery, retry policies, and DOM extraction scripts for palettes, fonts, or site verdicts.

PageFacet has no monthly base fee and ships turnkey outputs from one HTTP call or Hosted Streamable HTTP MCP endpoint (`https://mcp.pagefacet.dev/mcp`): desktop and mobile WebP screenshots, clean Markdown, Open Graph metadata, ComputedDesign tokens, browser-free DNS/TLS verdicts, HMAC-signed artifact URLs, and a 24-hour $0 shared public cache governed by a 5-rule privacy whitelist. All business failures cost $0, and hard `cost_budget` / `max_credits` caps stop over-spend with HTTP 422 at $0.

## Key points and data

- Pricing snapshot verified: `2026-12-29`.
- Cloudflare Browser Rendering: Workers Free (`10 min/day`, `3` conc) or Paid (`$5/mo` base + `10 hrs/mo`, `$0.09/hr` overage, `$2/mo` extra concurrent browser for Sessions).
- PageFacet PAYG v1.2: `$0` monthly fee, non-expiring wallet packs (`$10/$25/$50/$150`), `$0.50/1K` Reader MD / Site Check, `$3.00/1K` single / `$5.00/1K` dual screenshots with bundled ComputedDesign tokens and signed artifacts.
- Managed extras: built-in 24h `$0` cache, optional `+$6.00/1K` flat residential stealth, and Hosted MCP (`dev.pagefacet`).

## Read the full article

[PageFacet vs Cloudflare Browser Rendering on PageFacet →](https://pagefacet.dev/vs/cloudflare-browser-rendering)
