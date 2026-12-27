# PageFacet Capture, Billing & Privacy Methodology

This document explains how PageFacet renders public URLs, extracts ComputedDesign tokens, enforces deterministic v1.2 billing, and protects caller privacy.

## 1. Scope: Public URLs Only

PageFacet processes publicly accessible `http://` and `https://` URLs only. Requests targeting private, loopback, link-local, cloud metadata, or internal network addresses are rejected at validation time. Authenticated sessions, private dashboards, and access-restricted pages are out of scope.

## 2. Three-Facet Extraction Pipeline

1. **Visual Facet (`screenshots[]`)**: Headless Chromium captures deterministic desktop (`1440x900`) and/or mobile (`390x844`) viewports. Full-page mode captures up to `16,000px` height and sets `truncated: true` when the document exceeds that ceiling. Artifacts are served through short-lived HMAC-signed proxy URLs (`/v1/artifacts/{sha}`).
2. **Document Facet (`markdown`, `text`, `metadata`, `links`)**: Reader mode extracts structured content directly without launching a browser (`$0.50/1K`). Browser mode renders client-side JavaScript before extracting cleaned Markdown, Open Graph metadata, grouped links (`internal`, `external`, `social`), and a SHA-256 content digest (`contentSha256`).
3. **Design Facet (`ComputedDesign`)**: Browser captures inspect computed DOM styles directly from the rendered page to emit `theme` (`light`, `dark`, `unknown`), `fonts` (display/body/mono families), `colors` (semantic background, surface, primary text, muted text, accent), `radii`, and `layout` signals.

## 3. Honest Site Verdicts

Every capture and site check classifies the page outcome explicitly:

- `live`: public content loaded normally.
- `moved`: domain redirects cleanly to another canonical destination.
- `parked`: registrar parking or domain-for-sale placeholder detected.
- `blocked`: access control or anti-bot wall prevented content delivery.
- `error_page`: target returned an HTTP error or unrecoverable application error page.
- `unreachable`: DNS resolution, TLS handshake, or TCP connection failed.

## 4. Deterministic v1.2 Billing & Protections

- **Currency & Credits**: Clean Direct USD Wallet (`$1.00 = 10,000` internal credits, `0%` bonus distortion). Principal never expires.
- **$0 Business Failures**: Target `4xx`/`5xx` (including `404` and `500`), timeouts, empty shells, blocks, platform faults, and undelivered residential stealth attempts deduct `$0` (`0 cr`).
- **Partial Viewport Protection**: Dual PC+H5 screenshot requests that deliver only 1 viewport automatically settle at the Single rate (`$3.00/1K`).
- **Hard Per-Request Budget Ceilings**: Callers may supply `cost_budget` (USD, primary) and/or `max_credits` (integer alias). If the minimum executable cost exceeds the cap, PageFacet returns `HTTP 422 budget_exceeded` at `$0` before execution.
- **Managed Residential Stealth Guardrails**: Explicit opt-in (`stealth: "auto" | true`) adds `+$6.00/1K` (`+60 cr`) only when residential stealth actually delivers the page, with bounded byte caps (`4 MiB` paid single, `32 MiB` Deep total) and automatic cooldowns after `5` consecutive stealth failures (`15m` cooldown) or `5` identical failures per UTC hour.
- **14-Day Full Refund Policy**: Unused wallet packs with zero consumption, zero active reservations, and zero resource activity qualify for a full refund within 14 days (`14 x 24h`).

## 5. Privacy Modes & 5-Condition Public Cache Whitelist

- `privacy: "standard"` (default): Eligible public pages may share the `$0` 24-hour hot cache only when all 5 conditions pass:
  1. Zero custom `Cookie`, `Authorization`, or private request headers.
  2. Standard `https://` URL on default ports (`80`/`443`) with zero sensitive query parameters.
  3. Zero temporary preview, tunnel, local hosts, raw IP literals, or high-entropy token path segments.
  4. Zero `Cache-Control: private` or `no-store`, zero `X-Robots-Tag: noindex`, zero `<meta name="robots" content="noindex">`, and verdict is not `login`.
  5. Zero retention of caller-to-URL identity (`personId`, `apiKeyId`, email, IP, or headers).
- `privacy: "private"` (or `no_cache: true`): Isolated capture at standard rate, excluded from shared caching and public enrichment, with 24-hour artifact expiration.

## 6. Contact & Compliance

- General support: `support@pagefacet.dev`
- Security disclosures: `security@pagefacet.dev`
- Privacy & legal: `privacy@pagefacet.dev`, `legal@pagefacet.dev`
- Abuse & takedowns: `abuse@pagefacet.dev`
