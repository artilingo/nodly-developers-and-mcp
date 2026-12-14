# 00 · Public API Authentication, Quotas & Core Contract

> **Scope:** `/api/public/v1/**` (Enterprise API tiers: `apiStarter`, `apiScale`, `apiCustom`).
> **Spec:** `GET {APP_URL}/api/public/v1/openapi/en` (unauthenticated OpenAPI 3.1.0 JSON).

## 1. Base URL, Environments & URL Rules

- **Base URL:** `{APP_URL}/api/public/v1` (e.g., `https://nodly.link/api/public/v1`).
- **Environment selection:** Both live and sandbox share the **exact same base URL**. The key prefix selects the environment:
  - `ndl_live_...` → Live data, database persistence, quota/credit deduction, live webhooks.
  - `ndl_test_...` → Isolated Redis sandbox (`24h` TTL, max `1000` live sandbox links/account, `sbx-` slugs, excluded from live quotas/credits).
  - Every authenticated response includes `X-Nodly-Environment: live | sandbox`.
- **Zero query strings:** Never append `?key=val`. All parameters use path segments or JSON POST/PATCH/DELETE bodies.
- **No `Idempotency-Key` header:** Public API endpoints do not use or process `Idempotency-Key`.

## 2. Authentication Headers & Scopes

Send **both** headers on every authenticated request (`Bearer` tokens, `X-Api-Key`, and session cookies are rejected with `401`):

| Header | Format | Notes |
| :--- | :--- | :--- |
| `X-Nodly-Key` | `^ndl_(live\|test)_[a-z0-9]{16}$` | Issued in Developer Console (2FA required). |
| `X-Nodly-Secret` | `^[0-9a-f]{64}$` | Shown once on key creation or rotation. Server-side only; never ship to browsers/mobile apps. |

### Available Key Scopes
`links:read` · `links:write` · `qr:read` · `bio:read` · `bio:write` · `analytics:read` · `webhooks:manage`

## 3. Enterprise Tier Quotas & Sliding-Window Rate Limits

Rate limits use Redis 60-second sliding-window counters (`estimate = prev * (1 - elapsed/60) + current`). Rejected `429` hits also increment the counter. If the key specifies `rateLimitPerMin`, `min(key.rateLimitPerMin, tier.rpm)` applies per key alongside the account-wide `accountRpm`.

| Metric / Quota | `apiStarter` | `apiScale` | `apiCustom` | `sandbox` (`ndl_test_`) |
| :--- | :---: | :---: | :---: | :---: |
| Key `rpm` / Account `accountRpm` | `180` / `180` | `600` / `600` | `1200` / `1200` | `60` shared `sbx` rpm |
| Live API keys (`apiKeys`) | `3` | `10` | `25` | Shared within `apiKeys` |
| Monthly API links (`apiLinksPerMonth`) | `15,000` | `75,000` | `150,000` | `500` links / day (`1000` max stored) |
| Monthly tracked click events | `300,000` | `1,500,000` | `10,000,000` | Unlimited inside sandbox TTL |
| Active custom domains (per account) | `5` | `15` | `25` | N/A |
| Active campaigns (`campaigns`) | `20` | `40` | Unlimited (`-1`) | N/A |
| Bulk items max (`link_create` / UTM MCP) | `5` | `15` | `25` | N/A |
| Analytics history (`analyticsDays`) | Unlimited (`-1`) | Unlimited (`-1`) | Unlimited (`-1`) | 24h Redis summary |
| Webhook test triggers / day | N/A (`403 SANDBOX_ONLY`) | N/A (`403 SANDBOX_ONLY`) | N/A (`403 SANDBOX_ONLY`) | `100` / day |

> Above `apiLinksPerMonth`, live link creation falls back to purchased **Top-Up credits** before returning `402 QUOTA_EXCEEDED`.

## 4. Standard Envelope & Error Catalog

```json
// Success (200 / 201)
{ "ok": true, "data": { ... } }

// Error (4xx / 5xx) — Always branch on error.code, never on error.message
{ "ok": false, "error": { "code": "RATE_LIMIT_EXCEEDED", "message": "...", "details": { "scope": "account", "limit": 180, "retryAfter": 14 } } }
```

| HTTP | `error.code` | Cause & Recovery |
| :---: | :--- | :--- |
| `401` | `INVALID_API_CREDENTIALS` | Missing/malformed headers, revoked key, wrong secret, or inactive account (`suspended`/`deleted`/`pending`). |
| `402` | `PAYMENT_REQUIRED` · `QUOTA_EXCEEDED` | Account is not on `api*` tier (`details.requiredTier = apiStarter`), or monthly API/credit/domain/campaign quota exhausted. |
| `403` | `IP_NOT_ALLOWED` · `INSUFFICIENT_API_SCOPE` · `FEATURE_LOCKED` · `SANDBOX_ONLY` · `SANDBOX_NOT_SUPPORTED` | Client IP not in `allowedIps` (max 50 IPs/CIDRs); key missing `details.requiredScopes`; endpoint disallowed on live (`trigger-webhook`) or sandbox (`/bio`). |
| `404` | `LINK_NOT_FOUND` · `BIO_BLOCK_NOT_FOUND` · `NOT_FOUND` | Unknown ID, soft-deleted resource, or owned by another user. |
| `405` | `METHOD_NOT_ALLOWED` | Wrong HTTP verb (inspect `Allow` header). |
| `409` | `BIO_REVISION_CONFLICT` · `BIO_HEADER_EXISTS` · `BIO_BLOCK_LIMIT` · `SLUG_TAKEN` | Stale Bio `revision` (`details.currentRevision`), max `50` blocks, or taken slug (`details.restorable`). |
| `422` | `VALIDATION_ERROR` · `INVALID_DESTINATION_URL` · `INVALID_SLUG` · `RESERVED_SLUG` | Invalid JSON body or path segment (`error.details` lists offending fields). |
| `429` | `RATE_LIMIT_EXCEEDED` · `SANDBOX_LIMIT_EXCEEDED` | Sleep for `Retry-After` response header seconds before retrying. |
| `503` | `SERVICE_UNAVAILABLE` | Maintenance mode active; retry with exponential backoff. |

## 5. Auth Verification & Retry Strategy

1. Request validation order: `405` method → `401` credentials → `402` Enterprise tier → `403` IP allowlist → `403` scope → `429` sliding-window limits.
2. **Retry policy:** Retry ONLY `429` (wait `int(Retry-After)` + 50–250ms jitter) and transient `502/503/504` (exponential backoff, max 3 attempts). On `409 BIO_REVISION_CONFLICT`, re-fetch `GET /bio` (or read `details.currentRevision`) before retrying the mutation. Never retry `400/401/402/403/404/422`.
