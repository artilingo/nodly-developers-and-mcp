# 06 · R2 Media Assets & BioChain API

> **Prerequisite:** Read `00-auth-and-core.md` first.
> **Surface Split:**
> - **REST `/api/public/v1/bio*`**: Read & mutate BioChain **blocks** (`ndl_live_` keys ONLY; `ndl_test_` returns `403 SANDBOX_NOT_SUPPORTED`).
> - **MCP `/api/mcp/v1` Only**: R2 media uploads (`media_list`, `media_upload_from_url`, `media_upload_base64`), `bio_update_profile`, `bio_set_handle`, `bio_set_favicon`, `bio_design_schemes`, `bio_get_custom_code`, `bio_set_custom_code`, `bio_set_render_mode`.

## 1. REST BioChain Endpoints (`/api/public/v1/bio*`, Live Only)

| Method & Path | Scope | Notes |
| :--- | :--- | :--- |
| `GET /bio` | `bio:read` | Returns `{ profile, blocks[], addresses, capabilities }` and current `profile.revision`. |
| `POST /bio/blocks` | `bio:write` | Creates a block (`201` with `createdBlockId`, increments `revision`, emits `bio.updated` webhook). |
| `PATCH /bio/blocks/{id}` | `bio:write` | Partial update by `blockId`; requires current `revision`. `blockType` is immutable. |
| `DELETE /bio/blocks/{id}` | `bio:write` | Body `{ "revision": <int> }`. Deletes block (linked short link becomes tombstone; children of deleted `divider` reset `groupId = null`). |
| `POST /bio/reorder` | `bio:write` | Body `{ "revision": <int>, "blockIds": ["..."] }`. Must contain every block ID from `GET /bio` exactly once. |

## 2. Optimistic Locking, Quotas & Block Contracts

- **Optimistic Revision Lock:** Every mutation requires `revision: <int>` matching `profile.revision`. Stale values return `409 BIO_REVISION_CONFLICT` with `details.currentRevision`. Always serialize Bio writes sequentially.
- **Limits:** Max `50` blocks per profile (`409 BIO_BLOCK_LIMIT`); max `1` `header` block (`409 BIO_HEADER_EXISTS`).
- **Grouping:** Create a `divider` block (`displayStyle`: `heading` | `groupedList` | `groupedGrid2`), read `createdBlockId`, then pass `groupId: createdBlockId` on child blocks (`header`/`divider` cannot receive `groupId`).

| `blockType` | Valid `displayStyle` Presets | Required / Key Rules |
| :--- | :--- | :--- |
| `header` | `null` | `title` (<= 60 chars), `body` (<= 280), optional `mediaId` (`purpose = bioAvatar`). Max 1 per profile. |
| `socialIcons` | `iconText` \| `iconOnly` \| `textOnly` | `socialLinks[]`: 1–12 unique `{ platform, url }`. HTTP(S) links auto-create tracked Nodly short links. |
| `linkButton` | `solid` \| `outline` \| `soft` \| `featured` | Requires `title` (<= 120) & `destinationUrl`. Supports `body`, `badgeText`, `mediaId`, `iosUrl`, `androidUrl`, `appScheme`, `passQueryParams`. |
| `imageCard` | `mediaLeft` \| `mediaRight` \| `topBanner` \| `productTile` | **Requires `mediaId` (`bioBlockImage`)** + `imageFit` (`cover`\|`contain`). Optional `destinationUrl`, `ctaLabel` (<= 32), `badgeText`. |
| `videoEmbed` | `card` \| `compact` | Requires `bioMedia` feature (`premiumTier1+`/`api*`). Accepts YouTube or Vimeo `videoUrl` (stores provider + ID only). |
| `divider` | `heading` \| `groupedList` \| `groupedGrid2` | Section parent container (`title`, `badgeText`). |

> Feature gates: `imageCard`, `videoEmbed`, non-`nodly` themes require `bioMedia`; per-block `bgColor`/`textColor`/`accentColor` require `bioAccent` (otherwise `403 BIO_FEATURE_LOCKED`).

## 3. R2 Media Assets (`/m/{mediaId}`) — Uploaded via MCP or Web/Mobile

- **Upload purposes:** `bioAvatar`, `bioBlockImage`, `bioFavicon` (`premiumTier1+`/`api*` with handle or custom domain), `ogImage` (`premiumTier2+`/`api*` — WhatsApp link previews require `< 300 KB`, while Promo Kit / high-res platforms benefit from full resolution; MCP agents ask the user before compressing vs keeping high-res for mobile `Paylaş -> Görsel ve açıklamayla gönder -> WhatsApp`), `bioVideo` (MP4/WebM for Custom HTML+CSS).
- **Limits:** `10,485,760` bytes (`10 MB`) max per object; max `300` live media objects per account (`402 QUOTA_EXCEEDED`).
- **Verification:** URL uploads (`media_upload_from_url`) enforce strict SSRF protection (public HTTPS only, IP pinning, no redirects) plus magic-byte MIME verification. Objects are deduplicated by SHA-256 per `(account, purpose)`.
- **Public Serving:** Edge serves `GET /m/{mediaId}` from R2 while the asset is non-deleted, the owner account is active, and at least one BioChain block, link, profile avatar/favicon/OG preview, or custom showcase references it.

## 4. Custom HTML+CSS Showcase (`bio_set_custom_code`, MCP-Only)

Requires `premiumTier2+` or `api*` **AND** active `{handle}.nodly.link` or verified custom domain (`bio_get_custom_code` returns contract & current `revision`):
- Max sizes: **HTML `204,800` bytes (200 KB)**, **CSS `102,400` bytes (100 KB)**. Rendered inside `<main id="nodly-custom-stage">` (use `overflow-x: clip`, never assign `id="nodly-custom-stage"`).
- **Outbound `<a href>` gate:** Must be an active Nodly short link owned by the user (`https://nodly.link/{code}`, `https://{handle}.nodly.link/{slug}`, `https://{customDomain}/{slug}`), `#anchor`, `mailto:`, or `tel:`. Direct external URLs fail with `422 CUSTOM_CODE_EXTERNAL_HREF_FORBIDDEN`.
- **Forbidden constructs (`422 CUSTOM_CODE_DISALLOWED_CONSTRUCT`):** `<script>`, `<noscript>`, `<iframe>`, `<form>`, `<textarea>`, `<select>`, `<button>`, `<style>`, non-radio/checkbox `<input>`, `on*`, `autoplay`, `@import`, `expression()`, external `<img>` / CSS `url()`, SVG `<use>`/`<image>`/`<text>`.
- **Supported Playground Upgrades (Zero JS):** `<input type="radio"|"checkbox">` + `<label for>` state tabs/toggles, `<details name>` exclusive accordions, semantic `<time>`/`<mark>`/`<kbd>`/`<meter>`/`<progress>`, vector SVG gradients (`defs`/`linearGradient`/`radialGradient`/`clipPath` + CSS `url(#id)`), `<nodly-video src="...">`, and R2 `<video controls playsinline preload="metadata" poster="/m/{imgId}" src="/m/{videoId}">`. Full guide & examples: `../biochain-mcp/01-custom-html-css-playground.md`.
