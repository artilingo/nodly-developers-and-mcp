# 04 · Click Telemetry & Analytics Reporting

> **Prerequisite:** Read `00-auth-and-core.md` first.
> **Scope:** `analytics:read` (both REST Public API and MCP).

## 1. REST Endpoints (Per-Link Analytics)

| Method & Path | Environment | Behavior |
| :--- | :--- | :--- |
| `GET /api/public/v1/analytics/links/{id}/{range}` | Live & Sandbox | Preset windows: `7d`, `30d`, `90d`, `365d`, `all`. |
| `GET /api/public/v1/analytics/links/{id}/{fromUtc}/{toUtc}` | Live & Sandbox | Custom range using integer UTC epoch seconds (`fromUtc <= toUtc`). |

- **Live keys (`ndl_live_`):** Reads UTC daily analytics buckets. Soft-deleted links still return historical analytics.
- **Sandbox keys (`ndl_test_`):** Returns isolated Redis sandbox summary + daily/recent counts for sandbox links.

## 2. MCP Analytics Tools (Account, Link, Campaign & BioChain)

For aggregated **account**, **campaign**, or **BioChain page** reporting, use `POST /api/mcp/v1` with `analytics:read`:
- `analytics_summary`: `{ "subjectType": "account|link|campaign|bio", "subjectId": "optional for account/bio", "range": "7d|30d|90d|365d|all|custom", "fromUtc": 0, "toUtc": 0 }`
  - Returns total clicks, unique click estimate, window metadata, account conversion metrics (`todayClicks`, active/live counts), and `topLinks` / `topCampaigns`.
- `analytics_breakdown`: same arguments → returns `dailySeries[]` and top-`10` distributions per dimension.

## 3. Response Schema & Breakdown Keys

```json
{
  "ok": true,
  "data": {
    "subject": {
      "type": "link",
      "id": "1873311642018807808",
      "slug": "aB3xK9",
      "title": "Spring sale",
      "shortUrl": "https://nodly.link/aB3xK9",
      "campaignId": null
    },
    "totalClicks": 1284,
    "uniqueClicksEstimate": 1012,
    "dailySeries": [
      { "date": "2026-03-01", "label": "01.03.2026", "clicks": 214, "uniqueClicks": 170 }
    ],
    "countries": [{ "key": "TR", "clicks": 902, "uniqueClicks": 711, "percent": 70.2 }],
    "osBreakdown": [{ "key": "ios", "clicks": 640, "uniqueClicks": 510, "percent": 49.8 }],
    "deviceBreakdown": [{ "key": "mobile", "clicks": 1033, "uniqueClicks": 820, "percent": 80.5 }],
    "browserBreakdown": [{ "key": "safari", "clicks": 520, "uniqueClicks": 410, "percent": 40.5 }],
    "referrers": [{ "key": "instagram.com", "clicks": 710, "uniqueClicks": 580, "percent": 55.3 }],
    "targetBranches": [{ "key": "ios", "clicks": 605, "uniqueClicks": 490, "percent": 47.1 }],
    "meta": {
      "window": { "range": "30d", "from": "2026-02-01", "to": "2026-03-02", "days": 30, "clamped": false }
    }
  }
}
```

## 4. Retention Windows, Masking & Monthly Event Quotas

| Tier | Analytics Read Window | Breakdowns | Monthly Tracked Events / Fair Use |
| :--- | :---: | :---: | :--- |
| `free` (MCP only) | Forced `7d` (other segments ignored) | Server-masked schematic buckets | `50,000` / mo invisible fair-use cap |
| `premiumTier1` (MCP) | `90d` | Full top-10 breakdowns | `100,000` / mo invisible fair-use cap |
| `premiumTier2` (MCP) | `365d` | Full top-10 breakdowns | `200,000` / mo invisible fair-use cap |
| `premiumTier3` (MCP) | Unlimited (`-1`) | Full top-10 breakdowns | `250,000` / mo invisible fair-use cap |
| `apiStarter` / `apiScale` / `apiCustom` | Unlimited (`-1`) | Full top-10 breakdowns | `300,000` / `1,500,000` / `10,000,000` tracked events/mo |

- If a requested date range exceeds tier entitlement, the server clamps the window and sets `meta.window.clamped = true`.
- Exceeding `eventsPerMonth` stops detailed telemetry writes, while HTTP `302` redirects never stop.
