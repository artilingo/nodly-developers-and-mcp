# 00 · Nodly Built-In BioChain Mastery (Individual & Enterprise)

> **Audience:** External AI agents managing Nodly BioChain pages over **MCP (`POST /api/mcp/v1`)** for **Individual** (`free`, `premiumTier1..3`) or **Enterprise** (`apiStarter`, `apiScale`, `apiCustom`) accounts.
> **Core Rule:** Always run `plan_get` and `bio_design_schemes` first. Never build blindly without agreeing on a plan and staging media in Nodly R2 (`/m/{mediaId}`).

## 1. Unified Tier & Feature Gate Matrix

| Feature / Quota | `free` | `premiumTier1` | `premiumTier2` | `premiumTier3` | `apiStarter` / `apiScale` / `apiCustom` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| MCP Access & Built-in `blocks` | Yes (`header`, `linkButton`, `socialIcons`, `divider`) | Yes (all 6 block types) | Yes (all 6 block types) | Yes (all 6 block types) | Yes (all 6 block types) |
| Themes (`bioTheme`) & Layouts (`layoutKey`) | `nodly` / `classic` / `rounded` only | All 8 themes, all 4 layouts, all 5 button styles | All | All | All |
| Media Blocks (`imageCard`, `videoEmbed`) | Locked (`403 BIO_FEATURE_LOCKED`) | Unlocked | Unlocked | Unlocked | Unlocked |
| Custom `{handle}.nodly.link` (`bio_set_handle`) | Locked (`403 HANDLE_REQUIRES_PREMIUM`) | Unlocked (`30d` change cooldown) | Unlocked | Unlocked | Unlocked |
| Custom Favicon (`bio_set_favicon`) | Locked | Requires active handle | Active handle or custom domain | Active handle or custom domain | Active handle or custom domain |
| Custom Colours (`bgColor`/`textColor`/`accentColor` & `bioAccent`) | Locked | Profile accent only (`--ba`) | Full page + per-block colors | Full | Full |
| SEO Meta (`seoTitle`/`seoDescription`) & `ogImage` | Locked | SEO text unlocked | SEO text + `ogImage` unlocked | Unlocked | Unlocked |
| **Custom HTML+CSS Showcase (`bio_set_custom_code`)** | Locked (`403`) | Locked (`403`) | Unlocked (with handle or domain) | Unlocked (with handle or domain) | Unlocked (with handle or domain) |
| Custom Subdomains (`domain_add`) | `0` | `0` | `1` | `3` | `5` / `15` / `25` |
| Max Blocks / Live Media | `50` blocks / `300` files (`10 MB` max) | `50` / `300` | `50` / `300` | `50` / `300` | `50` / `300` |

> **Zero-Data-Loss Fallback:** If a user downgrades, unsupported blocks and custom code remain safely preserved; the server-side BioChain renderer simply skips locked blocks while active links stay preserved.

## 2. Mandatory Pre-Build Sequence & Revision Lock

1. **Inspect account & schemes:** Call `plan_get` → `bio_get` → `bio_design_schemes`.
2. **Ask render mode & intake:** Check `customCodeEligible`. Ask whether the user wants **native Nodly blocks (`blocks`)** or a **Custom HTML+CSS Showcase (`customCode`)**.
3. **Plan + Local Prep Folder First:** Agree on section order and visual archetype; ask the user to prepare/verify a local media folder (e.g., `bio-media/` for `bioAvatar`, `bioFavicon`, `ogImage`, `bioBlockImage`, optional `bioVideo`) before writing.
4. **Upload Assets to R2:** Call `media_list` to reuse existing assets or `media_presign_upload` / `media_upload_from_url` / `media_upload_base64` (`purpose`: `bioAvatar`, `bioBlockImage`, `bioFavicon`, `ogImage`). Before uploading `ogImage`, always ask the user whether to compress `< 300 KB` for WhatsApp link previews (risks quality loss) or upload full resolution for Promo Kit / high-res shares (using mobile app `Paylaş -> Görsel ve açıklamayla gönder -> WhatsApp`).
5. **Serialize Writes Sequentially:** **EVERY** Bio mutation increments `profile.revision` by `+1`. Never send parallel `bio_*` writes — pass the returned `profile.revision` into the next tool call (`409 BIO_REVISION_CONFLICT` includes `details.currentRevision`).

## 3. Built-In Renderer Nuances (How to Build Non-Generic Native Screens)

Nodly's native CSS engine contains automatic structural rules you can trigger deliberately via MCP calls:

### Nuance 1 — Trigger the Desktop Asymmetric Sticky Showcase (`.bio--showcase`)
- By default, simple link lists render as a centered `42rem` single column (`main.bio--compact`).
- **Trigger:** As soon as the page contains **at least one** `divider`, `imageCard`, `videoEmbed`, **OR `>= 4` stage blocks**, desktop (`>= 960px`) flips into **`72rem` 2-column showcase mode** (`minmax(290px, 340px)` sticky `.rail` + fluid `.stage` column) with frosted rail framing and subtle radial accent atmosphere.
- **How to use it:** Even on lean creator profiles, add a `divider` or `imageCard` to anchor desktop traffic in a real 2-column magazine layout rather than a narrow vertical column.

### Nuance 2 — Sticky `.rail` Docking (`header` + First `socialIcons`)
- The server-side layout automatically docks the single `header` block (avatar, `<h1>` title, verified badge `.ck`, bio copy) AND the **first** visible `socialIcons` block inside desktop's sticky left `.rail`.
- **Nuance 3:** Any **additional** `socialIcons` block renders inside `.stage`! Use the first `socialIcons` (`displayStyle: "iconOnly"` or `"textOnly"`) as clean header channels, and optionally place a detailed channel directory (`displayStyle: "iconText"`) inside a `.stage` section.

### Nuance 3 — `layoutKey` Structural Shifts (`classic` | `editorial` | `card` | `grid`)
- `editorial`: Left-aligns `.hd` header, avatar margin, `.so` social row, and `.d-wrap` section dividers — best for founders, engineers, and consultants who want publication alignment instead of centered linktree symmetry.
- `card`: Elevates `.hd`, `.so`, and `.grp` containers into distinct surface frames (`color-mix(in srgb, var(--fg) 5%, var(--bg))` + `1px` border).
- `grid`: Turns consecutive `linkButton` blocks AND `.grp-body` containers into a **2-column responsive CSS grid** (`@media (min-width: 560px)`).

### Nuance 4 — Automatic Odd-Item Full-Width Spotlight inside `groupedGrid2`
- When you create `blockType: "divider"` with `displayStyle: "groupedGrid2"` and nest **an odd number (3 or 5)** of child `imageCard` blocks inside it (`groupId = createdBlockId`), CSS `:last-child:nth-child(odd)` automatically stretches the **final tile across both columns (`grid-column: 1 / -1`)** and converts `productTile` into a **horizontal `40%` image / `60%` copy split feature card** on desktop showcase!
- **Recipe:** Put 2 regular tiles + 1 flagship offer tile (total 3) inside one `groupedGrid2` divider to get an asymmetric 2-up + 1 wide spotlight with zero custom CSS.

### Nuance 5 — Button Hierarchy & Restraint (`buttonHierarchyRules`)
- **Profile baseline:** Set `bio_update_profile` `buttonStyle` to `"soft"` or `"outline"` (not `"solid"`/`"pill"`), so secondary links recede cleanly.
- **Section accent CTA:** Use `displayStyle: "featured"` on **at most ONE** primary conversion `linkButton` per section; keep sibling buttons as `"soft"` or `"outline"`. Never stack two `featured` buttons consecutively.

### Nuance 6 — `imageCard` Choreography (`imageFit`, Static Gallery vs Tracked CTA)
- Use `topBanner` (`16:9`, expanding to `21:9` in desktop showcase) + `imageFit: "cover"` for editorial photography or launch banners.
- Use `productTile` (`4:3`) + `imageFit: "contain"` for hardware cutouts, book covers, or transparent PNGs (adds automatic inner padding).
- Use `mediaLeft` / `mediaRight` for horizontal feature callouts (automatically stacks cleanly at `< 560px`).
- **Pure visual card vs tracked link:** Omit `destinationUrl` on `imageCard` when you want a crisp static lookbook/quote frame (`<div>`); supply `destinationUrl` (+ optional `iosUrl`, `androidUrl`, `appScheme`, `ctaLabel`, `badgeText`) when clicking should record telemetry and route via a Nodly short link.

### Nuance 7 — Per-Block Accent Overrides (`bioAccent` · `premiumTier2+`/`api*`)
- Instead of painting every card bright green/orange, keep the global theme clean (`ivory`, `carbon`, `sand`, `midnight`) and pass `bgColor`, `textColor`, `accentColor` onto **just one** flagship `divider` group or spotlight `imageCard`/`linkButton` to create high-contrast visual hierarchy (`--bb`, `--bf`, `--ba` tokens).

### Nuance 8 — Custom Favicon (`bioFavicon`) & Non-Destructive Mode Switching
- Upload a `32x32–512x512` PNG/WebP/JPEG via `media_upload_*` with `purpose: "bioFavicon"`, then call `bio_set_favicon({ revision, faviconMediaId })` (works for both Individual `premiumTier1+` and Enterprise `api*` once a handle or active custom domain exists).
- Switching `bio_set_render_mode({ revision, renderMode: "blocks" | "customCode" })` never deletes blocks or custom HTML/CSS, letting teams A/B switch layouts or roll back instantaneously.
