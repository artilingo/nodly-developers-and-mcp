# 03 · Campaigns & Automated UTM Bulk Links

> **Prerequisite:** Read `00-auth-and-core.md` first (and `mcp-use-methods/00-mcp-connect.md` for MCP OAuth).
> **Surface Split:** Campaign management and bulk UTM variant generation live in **MCP (`POST /api/mcp/v1`)** (`campaign_list`, `campaign_create`, `campaign_update`, `campaign_create_links`) and the Web Console/Mobile API — there is **no** `/api/public/v1/campaigns` REST route.

## 1. Tier Quotas & Capability Gates

| Feature | `free` | `premiumTier1..3` | `apiStarter` | `apiScale` | `apiCustom` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Active campaigns (`campaigns`) | `0` (`402`) | `3` / `5` / `10` | `20` | `40` | Unlimited (`-1`) |
| `campaign_create_links` bulk UTM | Locked (`403`) | Locked (`403`) | Max `5` / call | Max `15` / call | Max `25` / call |

- Campaigns themselves do **not** consume link stock quotas; `campaign_create_links` creates tracked links charged to the Enterprise account's shared `apiLinksPerMonth` pool (or Top-Up credits).
- `campaign_create_links` requires **both** `campaigns:write` and `links:write` MCP OAuth scopes.

## 2. Campaign Management Tools (MCP)

| Tool | Scope | Parameters & Behavior |
| :--- | :--- | :--- |
| `campaign_list` | `campaigns:read` | `{ page: 1, perPage: 20 }` (max `100`). Returns link counts, total clicks, `utmDefaults`, `status`, and quota usage. |
| `campaign_create` | `campaigns:write` | `{ "name": "Q2 Launch", "utmDefaults": { "utm_source": "...", "utm_medium": "...", "utm_campaign": "q2_launch", "utm_term": null, "utm_content": null } }`. |
| `campaign_update` | `campaigns:write` | `{ "campaignId": "...", "name": "...", "status": "active\|paused\|archived", "utmDefaults": {...} }`. Unarchiving enforces active campaign quota. |

- Field limits: `utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content` each max `100` chars.

## 3. Bulk UTM Variant Generation (`campaign_create_links`)

Creates multiple tracked short links in one transaction, merging `utmDefaults` / per-variant `utm_*` onto each target URL cleanly:

```json
{
  "name": "campaign_create_links",
  "arguments": {
    "campaignId": "1873311642018806100",
    "destinationUrl": "https://shop.example.com/spring-sale",
    "scope": "domain",
    "customDomainId": "1873311642018805001",
    "variants": [
      {
        "utm_source": "instagram",
        "utm_medium": "bio",
        "utm_content": "hero_story",
        "slug": "ig-spring",
        "title": "Instagram Bio Spring"
      },
      {
        "utm_source": "newsletter",
        "utm_medium": "email",
        "utm_campaign": "vip_drop",
        "slug": "mail-spring",
        "title": "VIP Newsletter"
      }
    ]
  }
}
```

- `variants[]` rules: `1..bulkMax` items (`5`/`15`/`25` by Enterprise tier). Every variant requires `utm_source` and `utm_medium`; `destinationUrl`, `scope`, `slug`, `customDomainId`, `title`, and `isActive` can override campaign defaults per variant.
- **Individual accounts (`free`, `premiumTier1..3`):** `campaign_create_links` rejects with `403` (`FEATURE_LOCKED`). Create individual links with `link_create` passing `campaignId` instead.

## 4. Reporting & Attaching Existing Links

- To attach a single existing link to a campaign later, use MCP `link_update` (`{ "linkId": "...", "campaignId": "..." }`).
- To query aggregated campaign performance (note: campaign reports sum clicks of links **currently assigned** to that `campaignId`), call MCP `analytics_summary` or `analytics_breakdown` with `subjectType: "campaign"` and `subjectId: "{campaignId}"` (see `04-analytics.md`).
