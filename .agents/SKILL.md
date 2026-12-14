---
name: nodly-integration
description: Official integration guide for Nodly Enterprise Public API (/api/public/v1) and Nodly MCP Server (/api/mcp/v1). Covers URL shortening, custom domains, UTM campaigns, click analytics, HMAC webhooks, R2 media, BioChain builders, and OAuth 2.1 PKCE setup.
---

# Nodly Developer Kit (`.agents/`)

> **TOKEN-SAVING MANDATE (CRITICAL):**
> **DO NOT read all files in `.agents/` upfront.** Use [CALL_GRAPH.md](./CALL_GRAPH.md) below to locate the user's requested integration module, read **ONLY** `enterprise-api/00-auth-and-core.md` (or `mcp-use-methods/00-mcp-connect.md` for MCP) plus the **exact leaf module(s)** on that dependency path, and implement.

## Architectural Split: REST Public API vs MCP

| Dimension | REST Public API (`enterprise-api/`) | MCP Server (`mcp-use-methods/`) |
| :--- | :--- | :--- |
| **Primary Use Case** | Backend-to-backend services, high-volume single link creation, QR rendering, per-link analytics, Bio blocks API, sandbox webhook testing | AI IDE / agent interactive workflows, Enterprise bulk links (`items[]`), UTM bulk campaigns (`variants[]`), custom domains, R2 media uploads, Custom HTML+CSS BioChain |
| **Endpoint** | `POST/GET/PATCH/DELETE {APP_URL}/api/public/v1/**` | `POST {APP_URL}/api/mcp/v1` (Streamable HTTP JSON-RPC 2.0) |
| **Eligible Tiers** | **Enterprise API only:** `apiStarter`, `apiScale`, `apiCustom` (Individual returns `402 PAYMENT_REQUIRED`) | **All active 18+ accounts:** Individual (`free`, `premiumTier1..3`) & Enterprise (`apiStarter`, `apiScale`, `apiCustom`); per-tool plan feature & quota gates enforced automatically |
| **Authentication** | `X-Nodly-Key` (`ndl_live_...` \| `ndl_test_...`) + `X-Nodly-Secret` (64 hex); **no Bearer/cookie** | OAuth 2.1 + PKCE (`S256`) + RFC 7591 DCR → `Authorization: Bearer ndl_mcp_...` (or same-origin web session) |
| **URL Parameter Rule** | Path segments + JSON body only — **zero query strings** | JSON-RPC `params.arguments` object — **zero query strings** |
| **Sandbox Mode** | Prefix `ndl_test_*` → Redis-isolated 24h TTL (`X-Nodly-Environment: sandbox`, `sbx-*` codes) | Always operates against authenticated account (`live`); preflight with `plan_get` |

## Quick Dependency Routing

Read **only** the path matching your task (detailed tree & quotas in [CALL_GRAPH.md](./CALL_GRAPH.md)):

1. **Shorten / manage single URLs or QR codes (REST)** → `enterprise-api/00-auth-and-core.md` → `enterprise-api/01-links-and-bulk.md`
2. **Bulk URLs (`items[]`), custom domains, or UTM campaigns** → Check [CALL_GRAPH.md](./CALL_GRAPH.md) first: domains & campaigns use MCP (`domain_*`, `campaign_*`) + REST for single links (`02-domains.md`, `03-campaigns.md`)
3. **Click analytics & breakdowns** → `enterprise-api/00-auth-and-core.md` → `enterprise-api/04-analytics.md`
4. **Receive & verify webhooks (HMAC-SHA256)** → `enterprise-api/00-auth-and-core.md` → `enterprise-api/05-webhooks.md`
5. **Upload R2 assets (`/m/{id}`) via Enterprise REST** → `enterprise-api/00-auth-and-core.md` → `enterprise-api/06-media-and-bio.md`
6. **Connect Claude Code / Cursor / Antigravity / Codex via MCP** → `mcp-use-methods/00-mcp-connect.md` → `mcp-use-methods/01-workflows.md`
7. **Build a standout BioChain page (Individual & Enterprise via MCP):**
   - Native built-in blocks mastery → `mcp-use-methods/00-mcp-connect.md` → `biochain-mcp/00-native-blocks-mastery.md`
   - Custom HTML+CSS Playground + 30 Design Axes & Examples → `mcp-use-methods/00-mcp-connect.md` → `biochain-mcp/01-custom-html-css-playground.md`

## Hard Constraints (All Integrations)

- **Never invent URLs or headers:** `/api/public/v1` has **no** `Authorization: Bearer`, **no** `X-Api-Key`, **no** `Idempotency-Key` header, **no** `/links/bulk`, **no** `/campaigns`, and **no** `/domains` routes.
- **No query strings on Nodly routes:** Every REST parameter is a path segment (`/{page}/{perPage}`, `/{range}`) or JSON body field.
- **Branch on `error.code`, not `error.message`:** All REST errors return `{ "ok": false, "error": { "code": "...", "message": "...", "details": {...} } }`.
- **External browser for MCP OAuth:** Per RFC 8252, never open `/{locale}/oauth/authorize` inside a headless, embedded, or built-in AI browser.
