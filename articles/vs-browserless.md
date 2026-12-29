# PageFacet vs Browserless — Fixed Per-Call API vs Browser Units

Originally published at <https://pagefacet.dev/vs/browserless> on 2026-12-29 by Kai.

## Summary

This comparison evaluates Browserless and PageFacet across billing model, unit economics, proxy and CAPTCHA metering, failure billing, and output format as verified on December 29, 2026. Browserless provides cloud Chrome, BrowserQL, and Puppeteer/Playwright sessions billed in monthly expiring units (1 unit per 30 seconds of connection time), with plans spanning Free ($0 / 1K units), Prototyping ($35/month, $25 annual), Starter ($200/month, $140 annual), and Scale ($500/month, $350 annual). Overages bill at $0.0020 (Prototyping), $0.0017 (Starter), and $0.0015 (Scale) per unit, while datacenter proxies (~2 units/MB), residential proxies (~6 units/MB), and CAPTCHA solves (~10 units) scale with page weight.

PageFacet delivers finished desktop (1440×900) and mobile (390×844) screenshots, clean Markdown, HTML/Open Graph metadata, ComputedDesign tokens, and site reachability verdicts in a single deterministic HTTP call or Hosted Streamable HTTP MCP request. Its Direct USD Wallet uses non-expiring principal ($10, $25, $50, and $150 packs at $1.00 = 10,000 credits, 0% bonus) alongside a one-time non-expiring $0.30 Free Trial (3,000 credits, no card required). Flat rates are $0.50/1K Reader Markdown or Site Check, $1.50/1K Browser Markdown, and $3.00/1K single or $5.00/1K dual screenshots (+$1.00/1K per delivered viewport for full-page up to 16,000px). Optional managed residential stealth bills flat at +$6.00/1K delivered qualified pages, while business failures and eligible 24-hour public cache hits cost $0.

## Key points and data

- Pricing snapshot verified: `2026-12-29`.
- Browserless plans: `$0–$500/mo` monthly expiring units (`1` unit per `30s` session; ~`2` units/MB datacenter, ~`6` units/MB residential proxy).
- PageFacet PAYG v1.2: `$0.50/1K` Reader Markdown / Site Check, `$1.50/1K` Browser Markdown, `$3.00/1K` single / `$5.00/1K` dual Screenshot + Markdown + ComputedDesign.
- Guardrails: `$0` on business failures and eligible 24h cache hits, hard `cost_budget` / `max_credits` caps returning HTTP `422` at `$0`.

## Read the full article

[PageFacet vs Browserless on PageFacet →](https://pagefacet.dev/vs/browserless)
