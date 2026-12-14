# 01 · MCP Tool Catalog & Execution Workflows

> **Prerequisite:** Connect via `00-mcp-connect.md` first. Always inspect tool schemas with `tools/list` if exact field constraints are needed.

## 1. Complete MCP Tool Inventory (`45` Tools) & On-Demand Resources

| Domain Group | Tools (`scope`) |
| :--- | :--- |
| **Plan & Guides (`2`)** | `plan_get` (`plan:read`) — Inspect active `tier`, `accountType`, remaining quotas (`autoCodes`, `customSlugs`, `customDomains`, `campaigns`, `bioMaxBlocks`, `mediaMaxLive`, `bulkMax`, `analyticsDays`), and `features`/`featureTiers`. · `kit_guide_get` (any active auth) — Read any `.agents/` guide leaf or `downloads` R2 URLs on demand (`resources/list` + `resources/read` `nodly://kit/*` also supported). |
| **Links & QR (`9`)** | `link_list` (`links:read`), `link_get` (`links:read`), `link_check_slug` (`links:read`), `link_create` (`links:write`), `link_update` (`links:write`), `link_delete` (`links:write`), `link_restore` (`links:write`), `qr_get` (`qr:read`), `qr_generate` (`qr:write`). |
| **Domains (`6`)** | `domain_list` (`domains:read`), `domain_get` (`domains:read`), `domain_add` (`domains:write`), `domain_check` (`domains:write`), `domain_update` (`domains:write`), `domain_delete` (`domains:write`). |
| **Campaigns & Analytics (`6`)** | `campaign_list` (`campaigns:read`), `campaign_create` (`campaigns:write`), `campaign_update` (`campaigns:write`), `campaign_create_links` (`campaigns:write` + `links:write`), `analytics_summary` (`analytics:read`), `analytics_breakdown` (`analytics:read`). |
| **Media (`5`)** | `media_list` (`media:read`), `media_presign_upload` (`media:write`), `media_confirm_upload` (`media:write`), `media_upload_from_url` (`media:write`), `media_upload_base64` (`media:write`). |
| **BioChain (`13`)** | `bio_get` (`bio:read`), `bio_design_schemes` (`bio:read`), `bio_update_profile` (`bio:write`), `bio_create_block` (`bio:write`), `bio_update_block` (`bio:write`), `bio_delete_block` (`bio:write`), `bio_reorder_blocks` (`bio:write`), `bio_check_handle` (`bio:read`), `bio_set_handle` (`bio:write`), `bio_set_favicon` (`bio:write`), `bio_get_custom_code` (`bio:read`), `bio_set_custom_code` (`bio:write`), `bio_set_render_mode` (`bio:write`). |
| **Support (`4`)** | `support_list` (`support:read`), `support_get` (`support:read`), `support_create` (`support:write`), `support_reply` (`support:write`). |

## 2. Pre-Flight Rule (`plan_get` First)

Before creating links, custom domains, campaigns, or BioChain pages, call `plan_get`:
- Check `tier` (`free`, `premiumTier1..3`, `apiStarter`, `apiScale`, `apiCustom`), `bulkMax`, and `features.<key>`.
- Never retry a tool call blindly after `FEATURE_LOCKED` / `PAYMENT_REQUIRED` — read `structuredContent.error.details.requiredTier` and report the exact upgrade requirement.

## 3. BioChain Full Build Workflow (Mandatory Order)

Regardless of mode (`blocks` vs `customCode`), **ALL** images/videos stream from R2 (`/m/{mediaId}`) and **ALL** outbound links must be Nodly short links.

1. **Discover & Ask Mode:** Call `bio_design_schemes`. Check `customCodeEligible` (`true` requires `premiumTier2+` or `api*` **AND** active handle or verified custom domain). Ask the user: **native Nodly `blocks`** or **Custom HTML+CSS (`customCode`)**?
2. **Plan & Local Prep Folder First:** Agree on sections/visuals and establish a local media folder (e.g., `bio-media/` for avatar, favicon, `ogImage`, banner, product shots, optional MP4/WebM `bioVideo`).
3. **Upload R2 Assets:** Reuse `media_list` or upload via `media_presign_upload -> PUT -> media_confirm_upload` (local files > 10 KB), `media_upload_base64`, or `media_upload_from_url` (`purpose`: `bioAvatar` | `bioBlockImage` | `bioFavicon` | `ogImage` | `bioVideo`). For `ogImage`, ask the user before uploading/compressing whether to compress `< 300 KB` for WhatsApp link previews (risks quality loss) or upload full resolution for Promo Kit / high-res platforms (using app `Paylaş -> Görsel ve açıklamayla gönder -> WhatsApp`). Optionally claim handle (`bio_set_handle`) and attach favicon (`bio_set_favicon`).
4. **Execute by Mode (Serialize every write — `revision` increments +1 on each mutation):**
   - **Mode A (`blocks`):** Call `bio_update_profile` → create `divider` (`heading` \| `groupedList` \| `groupedGrid2`) → capture `createdBlockId` → create child blocks passing `groupId = createdBlockId`. Enforce `buttonHierarchyRules`: max **one** `displayStyle: "featured"` primary CTA per section; use `soft`/`outline` for secondary links.
   - **Mode B (`customCode`):**
     1. Call `bio_get_custom_code` for `#nodly-custom-stage` shell rules, `tagAttributes`, `addresses`, and `rules.designGuidelines` (advisory defaults; always honor explicit user style requests).
     2. Call `link_create` for **every** external `<a href>` target first (raw external URLs fail with `422 CUSTOM_CODE_EXTERNAL_HREF_FORBIDDEN`).
     3. Author HTML (`<= 200 KB`) + CSS (`<= 100 KB`) referencing only `/m/{mediaId}` images/videos, owned short links (`data-nodly-track="..."` optional), 0-JS CSS controls (`<input type="radio"|"checkbox">` + `<label>`, `<details name>`), SVG gradients/clipPaths (`url(#id)`), `<nodly-video src="...">`, and R2 `<video controls playsinline preload="metadata" poster="/m/{imgId}" src="/m/{videoId}">`. For 30 design axes & verified code patterns, read `../biochain-mcp/01-custom-html-css-playground.md` (or `../biochain-mcp/00-native-blocks-mastery.md` for native blocks mastery).
     4. Publish via `bio_set_custom_code({ revision, html, css, activate: true })`. Toggle non-destructively later with `bio_set_render_mode`.

## 4. Enterprise Bulk Shortening & UTM Campaign Sequence (`api*`)

1. Optional domain step: `domain_list` (or `domain_add` → CNAME DNS → `domain_check` until `active`).
2. `campaign_create` (`name`, `utmDefaults`).
3. Batch create:
   - Generic batch: `link_create({ items: [...] })` (`1..5` `apiStarter`, `1..15` `apiScale`, `1..25` `apiCustom`; Individual accounts get `403`).
   - UTM batch: `campaign_create_links({ campaignId, destinationUrl, scope, customDomainId, variants: [...] })`.
4. Read performance: `analytics_summary` / `analytics_breakdown` with `subjectType: "campaign"`.

## 5. Support Ticket Guardrails (`support_*`)

- **Explicit confirmation mandatory:** NEVER call `support_create` or `support_reply` without first displaying the planned title + summary to the user and obtaining explicit confirmation.
- **Account rules:** Max `5` open tickets (`SUPPORT_OPEN_LIMIT_REACHED`); turn-based reply lock (`SUPPORT_AWAITING_AGENT_REPLY` until staff replies); closed tickets reopen within `14` days (`TICKET_CLOSED` after).
