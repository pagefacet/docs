# PageFacet vs Microlink — Non-Expiring PAYG API vs Shared Monthly Quotas

Originally published at <https://pagefacet.dev/vs/microlink> on 2026-12-29 by Kai.

## Summary

This comparison evaluates Microlink and PageFacet across billing model, per-1,000 request cost, caching, capture formats, and agent tooling as verified on December 29, 2026. Microlink bundles screenshots, PDFs, metadata, brand extraction, Lighthouse insights, Markdown, functions, and media endpoints under a shared monthly request pool: Free ($0/mo, 5 requests/day, 2 concurrent, no card required), Hobby ($19/mo for 2,000 requests = $9.50/1K), selectable 10K/25K/300K/750K tiers, and Enterprise. Paid plans include up to 7-day edge caching (cache hits excluded from quota) and a 99.9% uptime SLA.

PageFacet charges no monthly base fee and focuses on deterministic desktop (1440×900) and mobile (390×844) WebP screenshots, clean Markdown, ComputedDesign tokens, DNS/TLS reachability verdicts, and multi-page Site Dossiers on non-expiring Direct USD Wallet credits ($10, $25, $50, and $150 packs at $1.00 = 10,000 credits, 0% bonus, plus a $0.30 cardless non-expiring Free Trial). Rates are $0.50/1K Reader Markdown or Site Check, $1.50/1K Browser Markdown, and $3.00/1K single or $5.00/1K dual screenshots (+$1.00/1K/vp full-page up to 16,000px). Eligible 24-hour shared public cache hits and business failures cost $0, guarded by per-request `cost_budget` / `max_credits` hard caps and Hosted Streamable HTTP MCP (`https://mcp.pagefacet.dev/mcp`).

## Key points and data

- Pricing snapshot verified: `2026-12-29`.
- Microlink Hobby: `$19/mo` for `2,000` shared requests (`$9.50/1K`), `7`-day edge cache, `99.9%` SLA, PDF/Lighthouse/media/functions extras.
- PageFacet PAYG v1.2: `$0.50/1K` Reader MD / Site Check, `$1.50/1K` Browser MD, `$3.00/1K` single / `$5.00/1K` dual screenshots, non-expiring wallet packs.
- Guardrails: `$0` on business failures and 24h public cache hits; hard `cost_budget` / `max_credits` caps (`HTTP 422 budget_exceeded` at `$0`).

## Read the full article

[PageFacet vs Microlink on PageFacet →](https://pagefacet.dev/vs/microlink)
