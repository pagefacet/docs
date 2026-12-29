# Detect Parked Domains, Redirects & Bot Blocks Before Rendering

Originally published at <https://pagefacet.dev/guides/detect-parked-domains-and-bot-blocks-via-api> on 2026-12-29 by Kai.

## Summary

Launching headless Chromium against dead, parked, or WAF-blocked domains wastes compute, clutters CRM enrichment tables, and silently poisons RAG indexes with HTTP 200 parking templates. This guide outlines a two-stage preflight pipeline using `POST /v1/site/check` ($0.50/1K, 5 credits) — browser-free DNS lookup, TLS expiry inspection, redirect chain tracing, and structured verdict emission — before calling `POST /v1/screenshot` ($3.00–$5.00/1K).

Six explicit verdicts separate live sites from noise: `live` (proceed to capture), `moved` (inspect `finalUrl` and update canonical), `parked` (skip screenshot and indexing), `blocked` (optional retry with `stealth: "auto"` and `cost_budget`), `error_page` (queue delayed retry or archive), and `unreachable` (drop immediately with zero browser spend). Triaging 10,000 customer domains with `/v1/site/check` costs $5.00 compared to $30.00 (single) or $50.00 (dual) for blind screenshot passes. Stealth is prohibited on site checks, keeping cost strictly capped under `max_credits: 5` (`cost_budget: "0.0005"`).

## Key points and data

- Preflight rate: `POST /v1/site/check` at `$0.50/1K` (`5 cr`), browser-free, stealth disabled.
- Six explicit verdicts: `live`, `moved`, `parked`, `blocked`, `error_page`, `unreachable`.
- Two-stage savings: triaging `10,000` domains costs `$5.00` (`6×` cheaper than `$30.00` blind single screenshots).
- Protections: `$0` on business failures and eligible 24-hour shared cache hits.

## Read the full article

[Detect Parked Domains, Redirects & Bot Blocks on PageFacet →](https://pagefacet.dev/guides/detect-parked-domains-and-bot-blocks-via-api)
