# Extract Website Design Tokens Programmatically via API

Originally published at <https://pagefacet.dev/guides/extract-website-design-tokens-programmatically> on 2026-12-29 by Kai.

## Summary

Modern websites store colors, fonts, border radii, and theme polarity inside hashed bundles, runtime utility classes, and cross-origin font CDNs. Parsing static HTML with an HTTP client leaves cascade overrides and computed RGB values unresolved. This guide covers reading `ComputedDesign` tokens inside the same rendered browser pass that produces desktop (1440×900) and mobile (390×844) screenshots, ensuring extracted JSON matches rendered pixels.

One `POST /v1/screenshot` call ($3.00/1K single, $5.00/1K dual PC+H5) returns screenshots, clean Markdown, HTML/Open Graph metadata, and four `ComputedDesign` groups: theme polarity (`light` or `dark`), typography (heading, body, and monospace families with source `google`/`self_hosted`/`system`, weight, and line-height), semantic color palettes (background, surface, text, muted, accent, border swatches with area share), and radii/layout structure. Pass `cost_budget` or `max_credits` for hard per-URL spend caps and keep `fresh: false` to reuse eligible 24-hour shared cache hits at $0.

## Key points and data

- Single-call output (`POST /v1/screenshot`): WebP screenshots + clean Markdown + metadata + `ComputedDesign` tokens.
- Four measured groups: theme polarity, typography stacks & webfont sources, semantic color palette with area share, and border-radius / layout markers.
- Pricing (v1.2 PAYG): `$3.00/1K` single, `$5.00/1K` dual PC+H5, `$0` eligible 24h shared cache hits and business failures.

## Read the full article

[Extract Website Design Tokens Programmatically on PageFacet →](https://pagefacet.dev/guides/extract-website-design-tokens-programmatically)
