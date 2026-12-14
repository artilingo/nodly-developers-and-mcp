# Nodly Developers & Remote MCP Server

> Official public documentation, OpenAPI 3.1 specification, and AI agent integration kit (`.agents/`) for **Nodly** (`nodly.link`) — smart device-aware short links, dynamic QR codes, BioChain link-in-bio storefronts, custom domains, and cookie-free click analytics.

- **Web & Docs:** [nodly.link/en/docs](https://nodly.link/en/docs) · [MCP Guide](https://nodly.link/en/docs/mcp) · [Pricing & Quotas](https://nodly.link/en/pricing)
- **Public Discovery & Search:** [Nodly Index](https://nodly.link/en/browser) · [BioChain Showcase Directory](https://nodly.link/en/discover) · [Official Showcase](https://bio.nodly.link/)
- **LLM Context:** [llms.txt](https://nodly.link/llms.txt) · [llms-full.txt](https://nodly.link/llms-full.txt)

---

## Two Integration Surfaces

| Surface | Endpoint | Who Can Use It | Auth & Core Capabilities |
| :--- | :--- | :--- | :--- |
| **Remote MCP Server** | `POST https://nodly.link/api/mcp/v1` | All active **18+** accounts (`Free`, `Core`, `Brand`, `Apex`, and `API Starter/Scale/Custom`) | **OAuth 2.1 + PKCE (`S256`)** · `45` tools across BioChain (`blocks` & Custom HTML+CSS), R2 media, links, bulk links, UTM campaigns, custom domains, QR codes, analytics, and support |
| **Enterprise Public REST API** | `https://nodly.link/api/public/v1` | Verified **Enterprise API** accounts (`apiStarter`, `apiScale`, `apiCustom`) | `X-Nodly-Key` (`ndl_live_*` / `ndl_test_*`) + `X-Nodly-Secret` · Single-link CRUD, QR PNG/SVG, BioChain blocks, link analytics, isolated Redis sandbox, and signed HMAC-SHA256 webhooks |

> **Zero Query Strings:** Nodly routes never use `?key=value` query strings. All parameters are clean path segments or JSON request bodies.

---

## 1. Connect via Remote MCP (`45` Tools · OAuth 2.1 + PKCE)

Nodly runs a remote **Streamable HTTP JSON-RPC 2.0** MCP server at `https://nodly.link/api/mcp/v1` with full OAuth discovery (`/.well-known/oauth-protected-resource`, `/.well-known/oauth-authorization-server`) and RFC 7591 Dynamic Client Registration (`POST /api/oauth/register`).

### Claude Code / Cursor / Antigravity / VS Code MCP (`mcp.json`)

```json
{
  "mcpServers": {
    "nodly": {
      "type": "http",
      "url": "https://nodly.link/api/mcp/v1"
    }
  }
}
```

If you prefer supplying an OAuth Bearer token via environment variable:

```json
{
  "mcpServers": {
    "nodly": {
      "type": "http",
      "url": "https://nodly.link/api/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${NODLY_MCP_TOKEN}"
      }
    }
  }
}
```

### Supported MCP Tool Groups (`45` Tools · `16` OAuth Scopes)

- **Plan & Guides (`2`):** `plan_get`, `kit_guide_get` *(also supports MCP `resources/list` & `resources/read` `nodly://kit/*` + prompt `biochain_full_setup`)*
- **Links & QR (`9`):** `link_list`, `link_get`, `link_check_slug`, `link_create`, `link_update`, `link_delete`, `link_restore`, `qr_get`, `qr_generate`
- **Custom Domains (`6`):** `domain_list`, `domain_get`, `domain_add`, `domain_check`, `domain_update`, `domain_delete`
- **Campaigns & Analytics (`6`):** `campaign_list`, `campaign_create`, `campaign_update`, `campaign_create_links`, `analytics_summary`, `analytics_breakdown`
- **Media (`5`):** `media_list`, `media_presign_upload`, `media_confirm_upload`, `media_upload_from_url`, `media_upload_base64`
- **BioChain (`13`):** `bio_get`, `bio_design_schemes`, `bio_update_profile`, `bio_create_block`, `bio_update_block`, `bio_delete_block`, `bio_reorder_blocks`, `bio_check_handle`, `bio_set_handle`, `bio_set_favicon`, `bio_get_custom_code`, `bio_set_custom_code`, `bio_set_render_mode`
- **Support (`4`):** `support_list`, `support_get`, `support_create`, `support_reply`

Detailed MCP workflows and BioChain design rules: [`.agents/mcp-use-methods/00-mcp-connect.md`](.agents/mcp-use-methods/00-mcp-connect.md) · [`.agents/mcp-use-methods/01-workflows.md`](.agents/mcp-use-methods/01-workflows.md).

---

## 2. Enterprise Public REST API (`/api/public/v1`)

Machine-readable OpenAPI 3.1.0 schema: [`openapi/nodly-public-v1.openapi.json`](openapi/nodly-public-v1.openapi.json) *(also served live at `https://nodly.link/api/public/v1/openapi`)*.

### Quickstart (Sandbox & Live Share the Exact Same URL)

Use a `ndl_test_*` key for isolated 24-hour Redis sandbox testing or `ndl_live_*` for production writes:

```bash
curl -sS -X POST "https://nodly.link/api/public/v1/links" \
  -H "X-Nodly-Key: $NODLY_KEY" \
  -H "X-Nodly-Secret: $NODLY_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "destinationUrl": "https://example.com/launch",
    "title": "Product Launch",
    "iosUrl": "https://apps.apple.com/app/id000000000",
    "androidUrl": "https://play.google.com/store/apps/details?id=com.example.app",
    "passQueryParams": true
  }'
```

### Available REST Scopes (`7`)

`links:read` · `links:write` · `qr:read` · `bio:read` · `bio:write` · `analytics:read` · `webhooks:manage`

> For outbound webhook HMAC-SHA256 verification (`PHP`, `Node.js`, `Python`), see [`.agents/enterprise-api/05-webhooks.md`](.agents/enterprise-api/05-webhooks.md).

---

## 3. Repository Structure

```text
nodly-developers-and-mcp/
├── README.md
├── server.json                             # Official MCP Registry remote server manifest
├── SECURITY.md
├── LICENSE
├── openapi/
│   └── nodly-public-v1.openapi.json        # OpenAPI 3.1.0 specification
└── .agents/                                # Ready-to-use AI coding agent skill kit
    ├── SKILL.md
    ├── CALL_GRAPH.md
    ├── enterprise-api/
    │   ├── 00-auth-and-core.md
    │   ├── 01-links-and-bulk.md
    │   ├── 02-domains.md
    │   ├── 03-campaigns.md
    │   ├── 04-analytics.md
    │   ├── 05-webhooks.md
    │   └── 06-media-and-bio.md
    ├── mcp-use-methods/
    │   ├── 00-mcp-connect.md
    │   └── 01-workflows.md
    └── biochain-mcp/
        ├── 00-native-blocks-mastery.md
        └── 01-custom-html-css-playground.md
```

---

## Security & Support

- See [SECURITY.md](SECURITY.md) for responsible disclosure and credential guidelines.
- Support: `support@nodly.link` · Legal & Imprint: [Terms](https://nodly.link/en/terms) · [Privacy](https://nodly.link/en/privacy).
