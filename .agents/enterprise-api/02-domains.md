# 02 · Custom Domains & Domain-Scoped Links

> **Prerequisite:** Read `00-auth-and-core.md` first (and `01-links-and-bulk.md` for REST link creation).
> **Surface Split:** Custom domain CRUD and DNS verification are exposed via **MCP (`domain_*` tools on `POST /api/mcp/v1`)**, the **Web Console**, and Mobile API — there is **no** `/api/public/v1/domains` REST endpoint. Once active, `/api/public/v1/links` uses `customDomainId` directly.

## 1. Constraints, Quotas & Domain States

- **Subdomains only:** Root/apex domains (`brand.com`) are rejected (`422 APEX_DOMAIN_NOT_SUPPORTED`). Register a subdomain such as `go.brand.com` or `links.brand.com` (4–253 chars, no scheme/path).
- **Quotas (undeleted domains excluding `suspended`):** `free` `0`, `premiumTier1` `0`, `premiumTier2` `1`, `premiumTier3` `3`, `apiStarter` `5`, `apiScale` `15`, `apiCustom` `25`. Exceeding limit returns `402 QUOTA_EXCEEDED`.
- **Lifecycle states:** `pending` → `active` | `failed` (if DNS/SSL verification does not pass within `12` hours) | `suspended` (tier downgrade) | `deleted`.
- **Root (`/`) routing on custom domain:**
  - `rootRedirectUrl: null` → serves the owner's BioChain storefront at `https://{hostname}/`.
  - `rootRedirectUrl: "https://..."` → issues HTTP `302` redirect at `https://{hostname}/`. Pointing a domain to itself is rejected (`422 SELF_REDIRECT_FORBIDDEN`).

## 2. Provisioning & Verification Workflow (MCP `domains:read` / `domains:write`)

| Step | MCP Tool | Required Scope | Input & Outcome |
| :---: | :--- | :--- | :--- |
| 1 | `domain_list` | `domains:read` | Optional `activeOnly: true` or `status: "pending\|active\|suspended\|failed"`. Returns `domainId`, `hostname`, `status`, `sslStatus`, CNAME target, `verificationError`. |
| 2 | `domain_add` | `domains:write` | `{ "hostname": "go.brand.com", "rootRedirectUrl": null }` → provisions Cloudflare custom hostname and returns DNS CNAME target record. |
| 3 | *(External DNS)* | — | Customer creates the returned `CNAME` record in their DNS provider pointing `go.brand.com` to Nodly's edge target. |
| 4 | `domain_check` | `domains:write` | `{ "domainId": "..." }` → triggers immediate DNS/SSL verification check (cron also polls pending domains) and returns updated status. |
| 5 | `domain_get` / `domain_update` | `domains:read/write` | `domain_update`: `{ "domainId": "...", "rootRedirectUrl": "https://brand.com" \| null }`. |
| 6 | `domain_delete` | `domains:write` | Deprovisions Cloudflare hostname. Existing links stay intact (retaining their `customDomainId`) and are reclaimable if the same user re-adds the hostname. |

## 3. Creating & Querying Links on a Verified Custom Domain (REST)

Once `status === "active"`, pass `scope: "domain"` and the `customDomainId` to REST `/api/public/v1/links` (or MCP `link_create`):

```json
// POST /api/public/v1/links (X-Nodly-Key + X-Nodly-Secret, scope: links:write)
{
  "scope": "domain",
  "customDomainId": "1873311642018805001",
  "slug": "spring-2026",
  "destinationUrl": "https://shop.brand.com/collections/spring",
  "passQueryParams": true
}
```

### Slug & Pool Validation Rules
- Always pass a non-empty `slug` (max `48` chars, lowercase alphanumeric + hyphens, validated against reserved system slugs).
- Check availability beforehand via MCP `link_check_slug` (`{ "slug": "spring-2026", "scope": "domain", "customDomainId": "..." }`), which also reveals `restorable: true` if soft-deleted by the same owner.
- Filter domain links via REST `POST /api/public/v1/links/search`:
  ```json
  { "hostScope": "dom:1873311642018805001", "isActive": true, "page": 1, "perPage": 20 }
  ```
- Note: `ndl_test_` sandbox keys do **not** read live custom domains; test domain-scoped flows with an `ndl_live_` key after DNS activation.
