# 01 · Short Links, Smart Routing & QR Codes

> **Prerequisite:** Read `00-auth-and-core.md` first.
> **Important:** REST `/api/public/v1/links` handles **single-link** CRUD, search, and QR generation. There is **NO** `/api/public/v1/links/bulk` endpoint. For native server-side bulk creation (`items[]`: `5` `apiStarter`, `15` `apiScale`, `25` `apiCustom`), use **MCP tool `link_create`** (see `mcp-use-methods/01-workflows.md`) or issue rate-aware `POST /api/public/v1/links` calls.

## 1. REST Endpoints (`/api/public/v1`)

| Method & Path | Scope | Notes |
| :--- | :--- | :--- |
| `POST /links` | `links:write` | Create a single short link (`201`). Root links always auto-generate an 8-char code (`slug` rejected on `root`). |
| `GET /links/page/{page}` | `links:read` | Paginated list (`page >= 1`, `perPage = 20`). |
| `GET /links/page/{page}/{perPage}` | `links:read` | Paginated list (`1 <= perPage <= 100`). |
| `POST /links/search` | `links:read` | Filter by `hostScope` (`root` \| `{handle}` \| `dom:{domainId}`), `search`, `isActive`, `page`, `perPage`. |
| `GET /links/{id}` | `links:read` | Fetch single link by Snowflake ID. |
| `PATCH /links/{id}` | `links:write` | Partial update (`destinationUrl`, `title`, smart routing, schedule, `qrConfig`). Purges edge Redis cache. `scope`/`slug` are immutable. |
| `DELETE /links/{id}` | `links:write` | Soft-delete tombstone (`edge` returns `410 Gone`; preserves code uniqueness & analytics). |
| `GET /links/{id}/qr/{format}` | `qr:read` | Returns raw `image/svg+xml` or `image/png` at `512` px using saved `qrConfig`. |
| `GET /links/{id}/qr/{format}/{size}` | `qr:read` | `format`: `svg` \| `png`; `size`: `256` \| `512` \| `1024`. |
| `POST /links/{id}/qr` | `qr:read` | One-off custom QR (`format`, `size`, `fgColor`, `bgColor`, `style`, `qrConfig`); **does not overwrite** saved `qrConfig`. |

## 2. Create / Update Payload Fields

| Field | Create | Update | Type & Rules |
| :--- | :---: | :---: | :--- |
| `destinationUrl` | **yes** | opt | `string` (`http://` or `https://`, max `2048` chars). |
| `scope` | opt | immutable | `root` (default) \| `user` (`{handle}.{root}`) \| `domain` (`customDomainId` required). |
| `customDomainId` | cond | immutable | Required Snowflake ID string when `scope = domain`. |
| `slug` | cond | immutable | Custom slug (max `48`). **Forbidden** when `scope = root`; required when `scope = user \| domain`. |
| `title` | opt | opt | `string \| null` (max `120` chars). |
| `iosUrl` | opt | opt | `string \| null` — redirect target for iPhone/iPad visitors (max `2048`). |
| `androidUrl` | opt | opt | `string \| null` — redirect target for Android visitors (max `2048`). |
| `appScheme` | opt | opt | `string \| null` — custom deep-link scheme tried first (`myapp://...`, max `255`). |
| `passQueryParams` | opt | opt | `bool` — forward incoming UTM / query parameters to destination. |
| `ogTitle` / `ogDescription` | opt | opt | Social preview title (max `120`) / description (max `300`). |
| `showInBio` | opt | opt | `bool` — expose as a link button on the user's Bio page (`default: false`). |
| `isActive` | opt | opt | `bool` (`default: true`). Inactive links stop redirecting (`404`/`410`). |
| `startsAt` / `expiresAt` | opt | opt | `int \| null` — UTC epoch seconds. Expired links fire `link.expired` webhook once processed. |
| `qrConfig` | opt | opt | `{ foreground: "#RRGGBB", background: "#RRGGBB", transparent: bool, moduleStyle: "square\|rounded\|dots", eyeStyle: "square\|rounded", logo: bool }`. |

## 3. Request & Response Examples

### Create Link (`POST /api/public/v1/links`)
```json
// Request
{
  "destinationUrl": "https://shop.example.com/spring-sale",
  "title": "Spring sale",
  "iosUrl": "https://apps.apple.com/app/id000000000",
  "androidUrl": "https://shop.example.com/app/android",
  "passQueryParams": true
}

// 201 Created Response
{
  "ok": true,
  "data": {
    "id": "1873311642018807808",
    "environment": "live",
    "scope": "root",
    "slug": "aB3xK9",
    "slugType": "autoCode",
    "customDomainId": null,
    "campaignId": null,
    "shortUrl": "https://nodly.link/aB3xK9",
    "qrUrl": "https://nodly.link/aB3xK9/qr",
    "title": "Spring sale",
    "destinationUrl": "https://shop.example.com/spring-sale",
    "iosUrl": "https://apps.apple.com/app/id000000000",
    "androidUrl": "https://shop.example.com/app/android",
    "appScheme": null,
    "passQueryParams": true,
    "ogTitle": null,
    "ogDescription": null,
    "showInBio": false,
    "isActive": true,
    "status": "active",
    "startsAt": null,
    "expiresAt": null,
    "createdVia": "api",
    "clickCount": 0,
    "createdAt": 1767225600,
    "createdAtIso": "2026-01-01T00:00:00Z",
    "updatedAt": 1767225600
  }
}
```

### Search Links (`POST /api/public/v1/links/search`)
```json
{ "hostScope": "root", "search": "spring", "isActive": true, "page": 1, "perPage": 20 }
```

### One-Off QR Override (`POST /api/public/v1/links/{id}/qr`)
```json
{ "format": "png", "size": 1024, "fgColor": "#14171A", "bgColor": "#FFFFFF", "style": "rounded" }
```
- Returns binary `image/png` (`Cache-Control: private, no-store`) or `image/svg+xml` with `width`/`height` attributes set to `{size}`.
- Default QR colors when unset: foreground `#14171A`, background `#F1F2F2`, `moduleStyle: "square"`, `eyeStyle: "square"`.
