# URL to Markdown for RAG & AI Agents: Clean Extraction Pipeline

Originally published at <https://pagefacet.dev/guides/url-to-markdown-for-rag-agents> on 2026-12-29 by Kai.

## Summary

Sending raw HTML to embedding models or agent context windows wastes tokens on navigation bars, inline scripts, and cookie banners. This engineering guide outlines a cost-bounded URL-to-Markdown ingestion pipeline for RAG and AI agents: route static documentation and articles through `reader` mode ($0.50/1K, 5 cr), reserve `browser` mode ($1.50/1K, 15 cr) for JavaScript-rendered SPAs, or pass `mode: "auto"` to escalate only when required.

Before chunking or embedding, inspect `data.verdict` (`live`, `moved`, `parked`, `blocked`, `error_page`, `unreachable`) so soft-404 and parked domains never pollute vector retrieval. Hash the normalized Markdown output using `contentSha256` to skip re-embedding unchanged pages. On every autonomous call, attach `cost_budget` (USD) or `max_credits` so ceiling breaches terminate at HTTP `422 budget_exceeded` for `$0`, backed by eligible 24-hour shared cache hits at `$0`.

## Key points and data

- Mode rates (PageFacet v1.2 PAYG): `reader` `$0.50/1K` (`5 cr`), `browser` `$1.50/1K` (`15 cr`), `auto` escalates only when needed.
- Pre-index quality gate: accept `data.verdict === "live"` only; skip parked/blocked/error pages.
- Deduplication: check `data.contentSha256` before chunking and vector DB upserts.
- Budget enforcement: pass `cost_budget` or `max_credits` on every tool call (`HTTP 422 budget_exceeded`, `$0`).

## Read the full article

[URL to Markdown for RAG & AI Agents on PageFacet →](https://pagefacet.dev/guides/url-to-markdown-for-rag-agents)
