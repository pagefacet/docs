# PageFacet vs Jina Reader — Flat-Rate Markdown, Screenshots & Design API

Originally published at <https://pagefacet.dev/vs/jina-reader> on 2026-12-27 by Kai.

## Summary

This comparison contrasts Jina Reader's token-billed model with PageFacet's flat per-URL rendering and extraction pricing as verified on December 27, 2026. Jina Reader charges $0.050 per 1M tokens ($50 minimum for 1B never-expiring tokens, or $0.045/1M at $500), averaging roughly $0.20/1K on ~4K-token articles while scaling to $0.50/1K at 10K tokens/page and ~$0.75/1K on 15K-token pages. It includes 10M free non-commercial tokens (CC-BY-NC), keyless 20 RPM reads, $0 failed requests, `X-Token-Budget` caps, optional screenshot/proxy headers, and an official Remote MCP endpoint (`https://mcp.jina.ai/v1`).

PageFacet provides flat per-URL billing starting at a $10 USD wallet pack (or $1.00 USDC prepaid top-up via x402) plus a commercial-ready non-expiring $0.30 Free Trial (3,000 credits = 600 Reader calls or 100 Single screenshots, 2 `stealth: "auto"` evals, and 1 Basic Site Dossier). Reader Markdown costs a flat $0.50/1K (5 cr) and Browser Markdown costs $1.50/1K (15 cr) regardless of document token length, while `/v1/screenshot` ($3.00/1K single, $5.00/1K dual PC+H5) bundles desktop/mobile screenshots, clean Markdown, metadata, and ComputedDesign tokens in one call with explicit site verdicts, $0 failures, $0 24-hour public cache hits, and Hosted MCP (`https://mcp.pagefacet.dev/mcp`).

## Key points and data

- Pricing snapshot verified: `2026-12-27`.
- Jina Reader pricing: `$0.050/1M` tokens (`$50` minimum, never expires), `~$0.20/1K` avg at `~4K` tokens/page, `$0.50/1K` at `10K` tokens/page, `10M` free CC-BY-NC tokens.
- PageFacet PAYG v1.2: flat `$0.50/1K` Reader Markdown and `$1.50/1K` Browser Markdown regardless of word count; `$10` starter pack or `$1.00` x402 USDC top-up; commercial `$0.30` Free Trial (`3,000 cr`).
- PageFacet multi-facet output: `/v1/screenshot` (`$3.00/1K` single / `$5.00/1K` dual) with ComputedDesign tokens, `/v1/site/check` (`$0.50/1K`), `/v1/site/dossier`, `$0` failures, and `$0` 24h cache hits.

## Read the full article

[PageFacet vs Jina Reader on PageFacet →](https://pagefacet.dev/vs/jina-reader)
