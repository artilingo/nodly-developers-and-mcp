# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in the Nodly Public API, MCP server, OAuth 2.1 flow, or documentation examples, please report it responsibly:

- **Email:** `support@nodly.link`
- **Public Abuse / Malicious Link Reports:** `https://nodly.link/en/abuse`

Please do **not** open public GitHub issues for security vulnerabilities or suspected bypasses.

## Credential Hygiene for Developers & AI Agents

Never commit live or sandbox Nodly credentials to any public repository or chat transcript:

- REST API Key IDs (`ndl_live_...`, `ndl_test_...`) and 64-character hex secrets (`X-Nodly-Secret`)
- Webhook HMAC signing secrets (`whsec_...`)
- MCP OAuth 2.1 access/refresh tokens (`ndl_mcp_...`, `ndl_mcpr_...`)

### OAuth 2.1 External Browser Mandate (RFC 8252)

When connecting via MCP (`POST https://nodly.link/api/mcp/v1`), AI assistants and desktop clients must open `/en/oauth/authorize` (or `/tr/oauth/authorize`) in the user's **external system browser** — never inside an embedded/sandboxed webview.

### Strict Clean-URL Policy

All Nodly Public API endpoints and MCP tools use path segments or JSON request bodies. Query strings are never used.
