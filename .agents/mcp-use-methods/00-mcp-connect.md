# 00 · MCP Server Connection & OAuth 2.1 Setup

> **Transport:** Streamable HTTP JSON-RPC 2.0 at `POST {APP_URL}/api/mcp/v1` (`protocolVersion`: `2025-03-26` or `2024-11-05`).
> **Eligibility:** Open to **all active 18+ (`isAdult = 1`) accounts** — Individual (`free`, `premiumTier1..3`) and Enterprise (`apiStarter`, `apiScale`, `apiCustom`).

## 1. OAuth 2.1 + PKCE (`S256`) & Discovery Endpoints

| Purpose | Method & Path | Details |
| :--- | :--- | :--- |
| MCP JSON-RPC | `POST /api/mcp/v1` | Accepts `Authorization: Bearer ndl_mcp_...` (or authenticated same-origin web session with Origin/CSRF check). `GET` returns `405`. Unauthenticated returns `401` + `WWW-Authenticate: Bearer resource_metadata="..."`. |
| Protected Resource | `GET /.well-known/oauth-protected-resource` | RFC 9728 metadata + supported scopes. |
| Auth Server Metadata | `GET /.well-known/oauth-authorization-server` | RFC 8414 endpoints, `S256` PKCE, grant types (`authorization_code`, `refresh_token`), `built_in_browser_supported: false`. |
| Dynamic Client Reg | `POST /api/oauth/register` | RFC 7591 DCR (`token_endpoint_auth_method: "none"`). `redirect_uris` must be loopback HTTP (`127.0.0.1` / `localhost` / `[::1]`) or SSRF-safe HTTPS. Rate-limited (`5/min`, `20/hr` per IP). |
| Consent Screen | `GET \| POST /{locale}/oauth/authorize` | Validates `code_challenge_method=S256`, requires user sign-in (+ 2FA if enabled) & scope approval; issues 5-min one-time `code`. |
| Token Exchange | `POST /api/oauth/token` | Exchanges `authorization_code` + PKCE `code_verifier` (or rotating `refresh_token`) for `ndl_mcp_*` (`3600s` TTL) + `ndl_mcpr_*` (`30d` TTL). |

> **CRITICAL RFC 8252 EXTERNAL BROWSER RULE:** Never open `/{locale}/oauth/authorize` inside a built-in, embedded, or headless AI browser. Always launch the user's external system browser (`xdg-open` / `open` / `Start-Process`) or print the clickable authorization URL directly in chat for the user to approve externally.

## 2. OAuth 2.1 Scopes (`16` Granular Scopes) & Rate Limits

`bio:read` · `bio:write` · `media:read` · `media:write` · `links:read` · `links:write` · `campaigns:read` · `campaigns:write` · `analytics:read` · `qr:read` · `qr:write` · `domains:read` · `domains:write` · `support:read` · `support:write` · `plan:read`

- **Rate limit:** `120` requests/min sliding window (`429 RATE_LIMIT_EXCEEDED` + `Retry-After`). Enterprise accounts also apply shared `accountRpm`.
- **Security Red Lines (Never Exposed via MCP):** Password/email/phone/2FA edits, account freeze/deletion, billing/subscription checkout/payment methods, and API key or MCP token minting/revocation.

## 3. Ready-to-Use IDE Client Configurations

### Claude Code / Cursor / Antigravity (`mcp.json` / `.mcp.json`)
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
- When targeting a staging/self-hosted domain, replace `https://nodly.link` with your exact `APP_URL`.
- Clients supporting RFC 9728/8414/7591 (Claude Code, Cursor, VS Code MCP, Antigravity) discover OAuth endpoints automatically on the initial `401` handshake.
- If manually injecting a personal OAuth token minted from Nodly's console/flow:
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

## 4. Verify Handshake (`initialize`)

```bash
curl -sS -X POST "https://nodly.link/api/mcp/v1" \
  -H "Authorization: Bearer $NODLY_MCP_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"agent-check","version":"1.0.0"}}}'
```
- Note: JSON-RPC notifications (`notifications/initialized`, no `id`) return `202 Accepted` with an empty body.
- Tool domain errors (such as `FEATURE_LOCKED`, `QUOTA_EXCEEDED`, `BIO_REVISION_CONFLICT`) return inside HTTP `200` MCP tool result with `isError: true` and `structuredContent.error.{code, status, message, details}`.
