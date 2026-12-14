# Nodly Integration Call Graph & Module Index

> Read **only** the dependency chain for your task. Never load all leaf files into context at once.

## Dependency Graph

```text
Task Entry (.agents/SKILL.md)
  │
  ├── [REST Public API — apiStarter / apiScale / apiCustom]
  │     └── enterprise-api/00-auth-and-core.md (~110 lines · headers, envelope, quotas, errors)
  │           ├── Short links & QR (REST) ─────────▶ enterprise-api/01-links-and-bulk.md (~125 lines · links:read/write, qr:read)
  │           ├── Custom domains + domain links ───▶ enterprise-api/02-domains.md (~100 lines · domains:* via MCP + REST scope=domain)
  │           ├── Campaigns & UTM bulk ────────────▶ enterprise-api/03-campaigns.md (~105 lines · campaigns:* via MCP + links:write)
  │           ├── Telemetry & click analytics ─────▶ enterprise-api/04-analytics.md (~105 lines · analytics:read · REST + MCP)
  │           ├── Outbound webhooks & HMAC-SHA256 ─▶ enterprise-api/05-webhooks.md (~125 lines · webhooks:manage + sandbox trigger)
  │           └── R2 media & BioChain ─────────────▶ enterprise-api/06-media-and-bio.md (~125 lines · bio:read/write REST + media:* MCP)
  │
  └── [MCP Server — Free / premiumTier1..3 / apiStarter..apiCustom]
        └── mcp-use-methods/00-mcp-connect.md (~65 lines · OAuth 2.1 PKCE S256, DCR, IDE configs)
              ├── General MCP 45-tool orchestration ──▶ mcp-use-methods/01-workflows.md (~52 lines · bulk, campaigns, media, guides, support)
              ├── BioChain Native Blocks (Free–Ent) ──▶ biochain-mcp/00-native-blocks-mastery.md (~68 lines · showcase split, grid spotlights, accents)
              └── BioChain HTML+CSS Playground ──────▶ biochain-mcp/01-custom-html-css-playground.md (~239 lines · 30 axes, 0-JS tabs, 3 verified examples)
```

```mermaid
flowchart LR
  SKILL["SKILL.md"] --> CG["CALL_GRAPH.md"]
  CG --> CORE["enterprise-api/00-auth-and-core.md"]
  CORE --> LINKS["01-links-and-bulk.md"]
  CORE --> DOM["02-domains.md"]
  CORE --> CAMP["03-campaigns.md"]
  CORE --> AN["04-analytics.md"]
  CORE --> WH["05-webhooks.md"]
  CORE --> BIO["06-media-and-bio.md"]
  DOM -. "bulk / domain_*" .-> MCPW
  CAMP -. "campaign_*" .-> MCPW
  CG --> MCPC["mcp-use-methods/00-mcp-connect.md"]
  MCPC --> MCPW["mcp-use-methods/01-workflows.md"]
  MCPC --> BIOM["biochain-mcp/00-native-blocks-mastery.md"]
  MCPC --> BIOC["biochain-mcp/01-custom-html-css-playground.md"]
```

## Task-to-Module Decision Table

| Task | Exact Read Path | Required Scopes | Eligible Tiers |
| :--- | :--- | :--- | :--- |
| Shorten / read / update / delete / QR links (REST) | `00-auth-and-core.md` → `01-links-and-bulk.md` | `links:read`, `links:write`, `qr:read` | `apiStarter`, `apiScale`, `apiCustom` |
| Batch-create links (`items[]`, 5/15/25) | `00-mcp-connect.md` → `01-workflows.md` (use MCP `link_create`) | `links:write` | `apiStarter` (5), `apiScale` (15), `apiCustom` (25) |
| Provision custom subdomain & link on it | `00-auth-and-core.md` → `02-domains.md` (+ `01-links-and-bulk.md`) | `domains:read/write` (MCP), `links:write` (REST) | `premiumTier2+` (MCP), `apiStarter+` (REST+MCP) |
| Create UTM campaigns & variant links | `00-auth-and-core.md` → `03-campaigns.md` (+ `01-workflows.md`) | `campaigns:read/write`, `links:write` | `premiumTier1+` (campaigns), `apiStarter+` (bulk UTM) |
| Query link / campaign / bio / account analytics | `00-auth-and-core.md` → `04-analytics.md` | `analytics:read` | `apiStarter+` (REST per-link), All active (MCP summary) |
| Verify HMAC webhook & test sandbox delivery | `00-auth-and-core.md` → `05-webhooks.md` | `webhooks:manage` (sandbox trigger) | `apiStarter`, `apiScale`, `apiCustom` |
| Manage BioChain via REST (`/api/public/v1/bio*`) | `00-auth-and-core.md` → `06-media-and-bio.md` | `bio:read/write` | `apiStarter`, `apiScale`, `apiCustom` (live key only) |
| Design bespoke Native BioChain (MCP) | `00-mcp-connect.md` → `biochain-mcp/00-native-blocks-mastery.md` | `plan:read`, `bio:*`, `media:*` | Individual (`free`–`premiumTier3`) & Enterprise (`api*`) |
| Build Custom HTML+CSS BioChain (MCP) | `00-mcp-connect.md` → `biochain-mcp/01-custom-html-css-playground.md` | `plan:read`, `bio:*`, `media:*`, `links:write` | `premiumTier2+` / `api*` + active handle or custom domain |
| Connect Claude Code / Cursor / Antigravity / Codex | `mcp-use-methods/00-mcp-connect.md` → `01-workflows.md` | Any subset of 16 MCP OAuth scopes | All active 18+ accounts |

## File Footprint Reference

| File | Lines | Bytes | ~Tokens | Primary Content |
| :--- | :---: | :---: | :---: | :--- |
| `SKILL.md` | 41 | — | ~1,040 | Entrypoint, REST vs MCP table, hard constraints |
| `CALL_GRAPH.md` | 69 | — | ~1,400 | Dependency tree, Mermaid graph, routing matrix |
| `enterprise-api/00-auth-and-core.md` | 71 | 5,490 | ~1,373 | Auth headers, envelopes, quotas, error catalog, retry rules |
| `enterprise-api/01-links-and-bulk.md` | 98 | 5,345 | ~1,337 | Link CRUD, search, QR, smart routing, MCP bulk note |
| `enterprise-api/02-domains.md` | 48 | 3,800 | ~950 | Subdomain DNS verification, CNAME, `scope: domain` linking |
| `enterprise-api/03-campaigns.md` | 64 | 3,605 | ~902 | Campaign CRUD, `utmDefaults`, `campaign_create_links` |
| `enterprise-api/04-analytics.md` | 66 | 3,706 | ~927 | Link analytics REST + account/campaign/bio MCP metrics |
| `enterprise-api/05-webhooks.md` | 88 | 3,976 | ~994 | Events, payloads, PHP/Node/Python HMAC-SHA256 verifiers |
| `enterprise-api/06-media-and-bio.md` | 47 | — | ~1,340 | REST `/bio` + R2 `/m/{mediaId}` + Custom HTML+CSS summary |
| `mcp-use-methods/00-mcp-connect.md` | 65 | 4,150 | ~1,038 | Streamable HTTP, OAuth 2.1 PKCE S256, DCR, IDE configs |
| `mcp-use-methods/01-workflows.md` | 50 | — | ~1,480 | 42-tool orchestration, BioChain & Bulk/Support sequences |
| `biochain-mcp/00-native-blocks-mastery.md` | 88 | — | ~2,150 | Native layout nuances, showcase rail, odd grid spotlight |
| `biochain-mcp/01-custom-html-css-playground.md` | 210 | — | ~3,450 | Upgraded 0-JS playground, 30 design axes, 3 verified examples |
