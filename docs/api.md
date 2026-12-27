# PageFacet REST API Reference

Base URL: `https://api.pagefacet.dev`
OpenAPI 3.1 Spec: [openapi.json](../openapi.json) · Live: <https://pagefacet.dev/openapi.json>
Support: `support@pagefacet.dev`

## Authentication

Pass your API key (`pgf_` prefix, stored in `PAGEFACET_API_KEY`) using either header:

- `Authorization: Bearer $PAGEFACET_API_KEY`
- `X-API-Key: $PAGEFACET_API_KEY`

Accountless pay-per-request access is available on direct-only synchronous routes using [x402 Base Mainnet USDC](x402.md).

## Pricing v1.2 Overview

PageFacet uses a non-expiring Direct USD Wallet PAYG balance where **`$1.00 = 10,000` internal credits**.

| Endpoint / Mode | Per 1K (USD) | Internal Credits |
| --- | ---: | ---: |
| `POST /v1/markdown` (`mode: "reader"`) | `$0.50` | `5 cr` |
| `POST /v1/markdown` (`mode: "browser"`) | `$1.50` | `15 cr` |
| `POST /v1/screenshot` (single viewport + Markdown + Metadata + ComputedDesign) | `$3.00` | `30 cr` |
| `POST /v1/screenshot` (dual PC `1440x900` + H5 `390x844`) | `$5.00` | `50 cr` |
| Full-page screenshot add-on (`full_page: true`, up to `16,000px`) | `+$1.00/vp` | `+10 cr/vp` |
| Optional managed residential stealth (`stealth: "auto" \| true`) | `+$6.00` | `+60 cr` |
| `POST /v1/site/check` (DNS, TLS, redirects, honest verdict) | `$0.50` | `5 cr` |
| `POST /v1/site/dossier` (`depth: "basic"`, 4 qualified direct pages) | `$16.00` | `160 cr` |
| `POST /v1/site/dossier` (`depth: "deep"`, per qualified page, max 10) | `$5.00/page` | `50 cr/page` |
| Deep Dossier residential stealth add-on (per stealth-delivered qualified page) | `+$6.00/page` | `+60 cr/page` |

All business failures (including target `404`/`500`, timeouts, empty shells, blocks, and undelivered stealth) and eligible 24-hour public cache hits (`X-Cache: HIT`) bill **`$0` (`0 cr`)**.

## Endpoints & cURL Examples

### 1. Extract Clean Markdown (`POST /v1/markdown`)

```bash
curl -sS https://api.pagefacet.dev/v1/markdown \
  -H "Authorization: Bearer $PAGEFACET_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com",
    "mode": "auto",
    "cost_budget": "0.0015",
    "fresh": false,
    "privacy": "standard"
  }'
```

Key response fields: `url`, `finalUrl`, `canonicalUrl`, `markdown`, `text`, `metadata`, `links` (`internal`, `external`, `social`), `contentSha256`, `verdict`, `renderMode`, `stealthEscalated`, `cacheHit`, `privacyMode`, `creditsUsed`, `creditsRemaining`, `requestId`, `fetchedAt`, and `receipt`.

### 2. Capture Screenshots, Markdown & ComputedDesign (`POST /v1/screenshot`)

```bash
curl -sS https://api.pagefacet.dev/v1/screenshot \
  -H "Authorization: Bearer $PAGEFACET_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com",
    "viewports": ["desktop", "mobile"],
    "full_page": false,
    "cost_budget": "0.0050",
    "privacy": "standard"
  }'
```

Key response fields: `screenshots[]` (signed `url`, `viewport`, `width`, `height`, `scope`, `sha256`, `contentType`, `expiresAt`, `truncated`), `markdown`, `metadata`, `design` (`ComputedDesign` with `theme`, `fonts`, `colors`, `radii`, `layout`), `contentSha256`, `verdict`, `cacheHit`, and `receipt`.

### 3. Check Site Reachability & Verdict (`POST /v1/site/check`)

```bash
curl -sS https://api.pagefacet.dev/v1/site/check \
  -H "Authorization: Bearer $PAGEFACET_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com",
    "fresh": false
  }'
```

Returns `verdict` (`live`, `moved`, `parked`, `blocked`, `error_page`, `unreachable`), `httpStatus`, `dnsResolved`, `tlsValid`, `tlsIssuer`, `tlsExpiresAt`, `redirects[]`, `signals[]`, and `receipt`. Stealth is prohibited on `/v1/site/check`.

### 4. Build Multi-Page Site Dossier (`POST /v1/site/dossier`)

```bash
curl -sS https://api.pagefacet.dev/v1/site/dossier \
  -H "Authorization: Bearer $PAGEFACET_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com",
    "depth": "basic",
    "cost_budget": "0.0160"
  }'
```

Returns `pages[]`, `screenshots[]`, `design`, `verification` (`socialLinks`, `emails`, `appStores`, `affiliateSignals`, `copyrightOwner`), `pricingAnnualDetected`, and `receipt`.

### 5. Poll Async Jobs (`GET /v1/jobs/{id}`)

Requests wait up to 15 seconds synchronously. Longer runs return `HTTP 202` with `job_id`, `status`, `endpoint`, `poll_url`, `request_id`, and `reserved_credits`.

```bash
curl -sS https://api.pagefacet.dev/v1/jobs/job_01J... \
  -H "Authorization: Bearer $PAGEFACET_API_KEY"
```

### 6. Inspect Account Balance & Limits (`GET /v1/account`)

```bash
curl -sS https://api.pagefacet.dev/v1/account \
  -H "Authorization: Bearer $PAGEFACET_API_KEY"
```

Returns `authenticated`, `access`, `creditsRemaining`, `reservedCredits`, `balanceUsd`, `tier`, `trial`, `trialStealthRemaining`, `trialBasicRemaining`, `stealthEnabled`, `concurrency`, `rpm`, `lanes`, `lowBalance`, and `today`.

### 7. Download Signed Artifacts (`GET /v1/artifacts/{sha}`)

Artifact URLs returned in `screenshots[]` are HMAC-signed proxy URLs with `exp`, `scope`, and `sig` query parameters.

## Per-Request Budget Caps & Response Headers

- `cost_budget`: primary hard USD ceiling (floored via `floor(USD * 10000)` credits).
- `max_credits`: optional integer compatibility alias. When both are supplied, the lower cap wins.
- Minimum executable cost above budget returns `HTTP 422 budget_exceeded` at `$0`.
- Response headers: `X-Cache` (`HIT` | `MISS` | `SKIP`), `X-Credits-Used`, `X-Credits-Remaining`, `X-Request-Id`.
- Every response includes `receipt` (`pricing_version: "v1.2"`, `charged_usd`, `reserved_usd`, `budget_usd`, `released_usd`, `charged_credits`, `reserved_credits`, `released_credits`, `cache_hit`, `delivered_viewports`, `stop_reason`).
