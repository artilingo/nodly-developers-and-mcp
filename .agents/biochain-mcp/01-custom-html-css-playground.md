# 01 · Custom HTML+CSS BioChain Playground & Design Axes (Individual & Enterprise)

> **Eligibility:** `premiumTier2`, `premiumTier3` (Individual) or `apiStarter`, `apiScale`, `apiCustom` (Enterprise) **AND** an active `{handle}.nodly.link` or verified custom domain (`bio_design_schemes` → `customCodeEligible === true`).
> **Pipeline:** `plan_get` → `bio_design_schemes` → `bio_get_custom_code` → local media prep → R2 upload (`/m/{mediaId}`) → `link_create` for EVERY external link → `bio_set_custom_code(activate: true)`.

## 1. Upgraded HTML+CSS Playground Specification

Your code executes inside `<main id="nodly-custom-stage">` (the shell stylesheet applies `box-sizing: border-box`, resets body margin, and styles responsive `.nodly-video-wrap`). Static HTML (`max 204,800 B` / `200 KB`) + static CSS (`max 102,400 B` / `100 KB`) are served under nonce CSP with automatic `/_nodly/track` click telemetry (`data-nodly-track="..."`).

| Capability Area | Allowed Playground Surface | Strict Security Red Lines (`422`) |
| :--- | :--- | :--- |
| **Structure & Semantics** | `main`, `section`, `header`, `footer`, `article`, `aside`, `nav`, `address`, `h1–h6`, `p`, `span`, `strong`, `em`, `b`, `i`, `u`, `s`, `small`, `sub`, `sup`, `mark`, `time[datetime]`, `abbr`, `cite`, `kbd`, `q`, `ul`/`ol`/`li`, `dl`/`dt`/`dd`, `figure`/`figcaption`, `blockquote`, `code`/`pre`, `table`/`caption`/`colgroup`/`col`/`thead`/`tbody`/`tr`/`th`/`td` | Never assign `id="nodly-custom-stage"` (`^[A-Za-z][A-Za-z0-9_-]{0,63}$`). No `<script>`, `<style>` inside HTML, `<noscript>`, `<base>`, `<meta>`, `<link>`. |
| **Zero-JS Interactive Controls** | **Pure-CSS State:** `<input type="radio" \| "checkbox" id="..." name="..." checked disabled>` + `<label for="...">` (triggers `:checked ~` & `:has(:checked)` tabs, switches, filters, drawers); **Exclusive Accordions:** `<details name="..." open>` + `<summary>`; **Gauges:** `<meter>`, `<progress>` | `<form>`, `<button>`, `<select>`, `<textarea>`, `action`, `form*`, and any `<input>` without `type="radio"` or `"checkbox"` reject with `422 CUSTOM_CODE_DISALLOWED_CONSTRUCT`. |
| **Owned Outbound Links** | `<a href="..." target="_blank\|_self" data-nodly-track="hero_cta">` — **ONLY** owned active Nodly short links (`nodly.link/{code}`, `{handle}.nodly.link/{slug}`, `{domain}/{slug}` created via `link_create`), `#anchor`, `mailto:`, `tel:` | Direct external `http(s)` `<a href>` throws `422 CUSTOM_CODE_EXTERNAL_HREF_FORBIDDEN`. Server auto-appends `rel="noopener noreferrer ugc"` on HTTP links. |
| **R2 Media & Video** | `<img src="/m/{mediaId}">` (or raster `data:image/*` / `R2_PUBLIC_URL`), `<video controls playsinline preload="metadata" poster="/m/{imgId}" src="/m/{videoId}">` (`bioVideo` MP4/WebM), `<nodly-video src="https://youtube.com/...\|https://vimeo.com/...">` | Raw `<iframe>`, `autoplay`, external image/pixel URLs, `poster` outside R2, and `srcset`/`srcdoc` are blocked. |
| **Vector SVG & Gradients** | `svg`, `defs`, `linearGradient`, `radialGradient`, `stop`, `clipPath`, `path`, `circle`, `ellipse`, `rect`, `line`, `polyline`, `polygon`, `g`; `stroke-dasharray`, `stroke-dashoffset`, `fill-opacity`, `stroke-opacity`, `clip-path="url(#id)"` | `<use>`, `<image>`, `<text>`, `<tspan>`, `<foreignObject>`, `<animate*>`, `href`/`xlink:href` on SVG, and external `url()` in `fill`/`stroke` remain blocked. |
| **Modern CSS Engine** | `:root` tokens, `@property`, `@container`, `@layer`, `:has()`, `:checked`, `@keyframes`, `@media`, CSS Grid/Flexbox, `clamp()`, `oklch()`, `color-mix()`, `backdrop-filter`, `scroll-snap-type`, `mask-image`, `overflow-x: clip`, `url(#id)` fragment refs | No `@import`, `@charset`, `@namespace` (protects visitor privacy/IPs), no `expression()`, `-moz-binding`, `behavior:`, or external CSS `url(...)`. |

## 2. Precedence & Anti-Slop Design Axes Matrix (30 Composable Axes)

> **Precedence Rule:** Explicit user style requests **always win** (honor card grids, pills, emojis, or neon gradients immediately if asked). Apply the anti-slop multi-axis framework whenever the user leaves aesthetic direction open.

### Anti-Slop Checklist (Default Craft Baseline)
1. **Never clone generic 3–4 identical rounded icon+title+2-line cards** stacked over a centered gradient hero.
2. **No bloated pill CTAs (`padding: 18px 36px; border-radius: 999px`)** everywhere; use crisp controls (`10px 18px`, `6px–10px` radius), hairline action rows, or underlined links.
3. **5-Token `:root` Discipline:** Limit default palettes to `--bg`, `--surface`, `--ink`, `--muted`, `--accent` (`>= 4.5:1` contrast, zero default `#6366f1 -> #a855f7` AI purple gradients).
4. **Concrete, Verifiable Copy:** Replace emojis (`🚀✨🔥`) and fluff ("Unlock your potential") with `<time>`, `<kbd>`, real metrics (`tabular-nums`), handles, and concrete verbs.

### 30 Design Axes Across 6 Orthogonal Dimensions (Mix 1 from each to eliminate template lookalikes)

| Dimension | Selectable Design Axes (Combine Freely) |
| :--- | :--- |
| **A. Spatial Skeleton** | **1.** Asymmetric Sticky Bio Rail + Scroll Index · **2.** Swiss 12-Col Broadsheet Spec Ledger · **3.** Narrow Editorial Monograph (`58ch`) · **4.** 50/50 Split Gallery Stage · **5.** Heterogeneous Bento Grid (`span 2` anchor + compact telemetry tiles) |
| **B. Rhythm & Navigation** | **6.** `1px` Hairline Directory Rows · **7.** Zero-JS `:checked` Radio Tabbed Switcher · **8.** Exclusive `<details name="group">` FAQ/Spec Accordion · **9.** Horizontal `scroll-snap-type: x mandatory` Lookbook Shelf · **10.** Sticky Top Breadcrumb + `#anchor` Jump Strip (`overflow-x: clip`!) |
| **C.** **Surface & Borders** | **11.** Warm Newsprint Paper (`#F7F5F0`) + Charcoal Ink · **12.** Matte Obsidian (`#0D0F12`) + `1px` Architectural Borders · **13.** CAD Blueprint Coordinate Grid (`linear-gradient` CSS hairline mesh) · **14.** Smoked Glass Layer (`backdrop-filter: blur(12px)`) over Subtle Ambient Glow · **15.** Brutalist Sharp-Corner Offset Rules (`border-radius: 2px`) |
| **D. Typography & Data** | **16.** Editorial `clamp()` Display (`-0.03em`, `1.05`) + `0.72rem` Uppercase Micro-Labels (`0.08em`) · **17.** Monospace Engineering Console (`ui-monospace`, `<kbd>`, `tabular-nums`) · **18.** Classical Humanist Serif Showcase (`Georgia`, italic accents) · **19.** Compact Key-Value `<dl>` / `<table>` Spec Sheet · **20.** Drop-Cap Lead + Pull-Quote Monolith |
| **E. Chromatic Polarity** | **21.** Bone / Forest Ink (`#F6F3EC` / `#102A20` / `#B45309`) · **22.** Slate Nocturne (`#0B1220` / `#E2E8F0` / `#38BDF8`) · **23.** Swiss International Vermilion (`#FFFFFF` / `#111111` / `#DC2626`) · **24.** Industrial Zinc (`#18181B` / `#F4F4F5` / `#F59E0B`) · **25.** Sand Dune Minimal (`#FAF7F2` / `#27221E` / `#009C66`) |
| **F. Pure-CSS Mechanics** | **26.** `:has(#view-compact:checked)` Layout Density Switch · **27.** Animated Inline `<svg>` Stroke-Dash Ring (`linearGradient` + `@keyframes`) · **28.** CSS `<meter>` / `<progress>` Capacity & Stack Bars · **29.** `:hover` Hairline Row Reveal Arrows · **30.** Responsive `@container` Adaptive Card Reflow |

## 3. Production Reference Examples (Verified Safe on `BioCustomCodeGuard`)

> Replace `{HANDLE_SLUG}`, `/m/{MEDIA_ID}`, and `https://nodly.link/{CODE}` with real IDs created via `media_upload_*` and `link_create`.

### Pattern A · Swiss Editorial Studio Index (`Axes: 1 + 6 + 11 + 16 + 23 + 29`)
Clean warm-paper broadsheet with sticky sidebar, `<time>` release ledger, and zero card-grid bloat.

```html
<!-- HTML -->
<div class="sw-wrap">
  <aside class="sw-rail">
    <div class="sw-mark" aria-hidden="true">
      <svg viewBox="0 0 36 36" width="36" height="36">
        <defs><linearGradient id="swGrad" x1="0%" y1="0%" x2="100%" y2="100%"><stop offset="0%" stop-color="#dc2626"/><stop offset="100%" stop-color="#111111"/></linearGradient></defs>
        <rect x="2" y="2" width="32" height="32" rx="4" fill="url(#swGrad)"/>
        <path d="M11 24V12l14 12V12" fill="none" stroke="#ffffff" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
      </svg>
    </div>
    <p class="sw-micro">STUDIO INDEX · ISTANBUL / UTC+3</p>
    <h1>Kuzey Demir</h1>
    <p class="sw-bio">Industrial designer &amp; systems typographer shipping physical objects and static web manuals.</p>
    <div class="sw-actions">
      <a class="sw-btn-primary" href="https://nodly.link/kuzey001" data-nodly-track="book_consult">Book Consultation</a>
      <a class="sw-link" href="mailto:hello@example.com">hello@example.com</a>
    </div>
  </aside>

  <div class="sw-stage">
    <p class="sw-micro">SELECTED RELEASES · 2024–2026</p>
    <ul class="sw-ledger">
      <li><a href="https://nodly.link/kuzey002" data-nodly-track="release_01"><time datetime="2026-02">2026.02</time><span class="sw-row-t">Field Manual 04 — Tactile Switches</span><span class="sw-row-m">PDF / 48 pp -&gt;</span></a></li>
      <li><a href="https://nodly.link/kuzey003" data-nodly-track="release_02"><time datetime="2025-11">2025.11</time><span class="sw-row-t">Baseline Scale Calculator</span><span class="sw-row-m">Web / Open -&gt;</span></a></li>
      <li><a href="https://nodly.link/kuzey004" data-nodly-track="release_03"><time datetime="2025-06">2025.06</time><span class="sw-row-t">PBT Greyline Keycap Archive</span><span class="sw-row-m">Spec / ISO -&gt;</span></a></li>
    </ul>

    <p class="sw-micro">SPECIFICATION &amp; FAQ</p>
    <details class="sw-acc" name="studio-faq" open>
      <summary>Retainer availability for Q2</summary>
      <p>Two advisory slots open for hardware industrial design and design-system architecture.</p>
    </details>
    <details class="sw-acc" name="studio-faq">
      <summary>Print &amp; fabrication partners</summary>
      <p>Small-batch CNC aluminum and Risograph print runs produced locally with tracked global dispatch.</p>
    </details>
  </div>
</div>
```

```css
/* CSS */
:root { --bg: #F7F5F0; --surface: #FFFFFF; --ink: #111111; --muted: #5C5953; --accent: #DC2626; }
#nodly-custom-stage { background: var(--bg); color: var(--ink); font: 16px/1.6 system-ui, -apple-system, sans-serif; overflow-x: clip; }
.sw-wrap { max-width: 1080px; margin: 0 auto; padding: clamp(24px, 5vw, 56px) 20px; display: grid; grid-template-columns: minmax(260px, 320px) minmax(0, 1fr); gap: 48px; align-items: start; }
.sw-rail { position: sticky; top: 32px; display: grid; gap: 14px; }
.sw-micro { margin: 0; font-size: 0.72rem; letter-spacing: 0.08em; text-transform: uppercase; color: var(--muted); font-weight: 600; }
.sw-rail h1 { margin: 0; font-size: clamp(2rem, 4vw, 2.75rem); letter-spacing: -0.03em; line-height: 1.05; }
.sw-bio { margin: 0; max-width: 62ch; color: var(--muted); }
.sw-actions { display: flex; flex-wrap: wrap; align-items: center; gap: 14px; margin-top: 6px; }
.sw-btn-primary { display: inline-block; padding: 10px 18px; border-radius: 6px; background: var(--ink); color: var(--bg); text-decoration: none; font-weight: 600; font-size: 0.92rem; }
.sw-btn-primary:hover { background: var(--accent); }
.sw-link { color: var(--ink); text-underline-offset: 4px; font-size: 0.92rem; }
.sw-ledger { list-style: none; margin: 12px 0 36px; padding: 0; border-top: 1px solid color-mix(in srgb, var(--ink) 16%, transparent); }
.sw-ledger li a { display: grid; grid-template-columns: 76px minmax(0, 1fr) auto; gap: 14px; align-items: baseline; padding: 14px 4px; border-bottom: 1px solid color-mix(in srgb, var(--ink) 16%, transparent); color: inherit; text-decoration: none; font-variant-numeric: tabular-nums; }
.sw-ledger li a:hover { background: var(--surface); padding-left: 10px; }
.sw-ledger time, .sw-row-m { font-size: 0.84rem; color: var(--muted); font-family: ui-monospace, monospace; }
.sw-row-t { font-weight: 600; }
.sw-acc { border-top: 1px solid color-mix(in srgb, var(--ink) 16%, transparent); }
.sw-acc:last-of-type { border-bottom: 1px solid color-mix(in srgb, var(--ink) 16%, transparent); }
.sw-acc summary { cursor: pointer; padding: 14px 4px; font-weight: 600; list-style: none; }
.sw-acc p { margin: 0 0 16px; padding-left: 4px; color: var(--muted); max-width: 62ch; }
@media (max-width: 768px) { .sw-wrap { grid-template-columns: 1fr; gap: 32px; } .sw-rail { position: static; } .sw-ledger li a { grid-template-columns: 1fr; gap: 4px; } }
```

### Pattern B · Zero-JS Pure-CSS Tabbed Engineering Console (`Axes: 5 + 7 + 12 + 17 + 24 + 27`)
Obsidian matte showcase using `<input type="radio">` + `<label>` state tabs (`0 JS`), `<meter>`, `<kbd>`, and animated SVG gauge.

```html
<!-- HTML -->
<div class="cd-shell">
  <header class="cd-top">
    <div class="cd-brand">
      <svg class="cd-ring" viewBox="0 0 48 48" width="44" height="44" aria-hidden="true">
        <defs><linearGradient id="cdAmber" x1="0%" y1="0%" x2="100%" y2="0%"><stop offset="0%" stop-color="#F59E0B"/><stop offset="100%" stop-color="#FDE68A"/></linearGradient></defs>
        <circle cx="24" cy="24" r="19" fill="none" stroke="#27272A" stroke-width="4"/>
        <circle cx="24" cy="24" r="19" fill="none" stroke="url(#cdAmber)" stroke-width="4" stroke-dasharray="92 120" stroke-linecap="round"/>
      </svg>
      <div><p class="cd-micro">V2.4 FIRMWARE · ONLINE</p><h1>Arc Telemetry Node</h1></div>
    </div>
    <a class="cd-cta" href="https://nodly.link/arc00001" data-nodly-track="read_docs">Read Spec <kbd>↗</kbd></a>
  </header>

  <section class="cd-tabs">
    <input class="cd-radio" type="radio" name="cdtab" id="cd-t1" checked>
    <input class="cd-radio" type="radio" name="cdtab" id="cd-t2">
    <input class="cd-radio" type="radio" name="cdtab" id="cd-t3">
    <div class="cd-bar">
      <label for="cd-t1">01 · Overview</label>
      <label for="cd-t2">02 · Endpoints</label>
      <label for="cd-t3">03 · Hardware Video</label>
    </div>

    <div class="cd-panel cd-p1">
      <p class="cd-lead">Sub-15ms edge packet routing with zero runtime JS bloat and hardware-verified uptime.</p>
      <dl class="cd-specs">
        <div><dt>P99 Edge Latency</dt><dd>11.4 ms <meter value="0.92" min="0" max="1">92%</meter></dd></div>
        <div><dt>Active POPs</dt><dd>312 locations</dd></div>
      </dl>
    </div>

    <div class="cd-panel cd-p2">
      <ul class="cd-links">
        <li><a href="https://nodly.link/arc00002" data-nodly-track="sdk_dl">Download CLI Kit <mark>v2.4</mark></a></li>
        <li><a href="https://nodly.link/arc00003" data-nodly-track="status_chk">Live Telemetry Status</a></li>
      </ul>
    </div>

    <div class="cd-panel cd-p3">
      <nodly-video src="https://www.youtube.com/watch?v=dQw4w9WgXcQ" title="Arc Hardware Walkthrough"></nodly-video>
    </div>
  </section>
</div>
```

```css
/* CSS */
:root { --bg: #0D0F12; --surface: #15181E; --ink: #F4F4F5; --muted: #9CA3AF; --accent: #F59E0B; }
#nodly-custom-stage { background: var(--bg); color: var(--ink); font: 15px/1.6 system-ui, -apple-system, sans-serif; overflow-x: clip; }
.cd-shell { max-width: 820px; margin: 0 auto; padding: 36px 20px; display: grid; gap: 28px; }
.cd-top { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 16px; padding-bottom: 20px; border-bottom: 1px solid #27272A; }
.cd-brand { display: flex; align-items: center; gap: 14px; }
.cd-ring { animation: cdspin 14s linear infinite; }
@keyframes cdspin { to { transform: rotate(360deg); } }
.cd-micro { margin: 0; font-size: 0.72rem; letter-spacing: 0.08em; text-transform: uppercase; color: var(--accent); font-family: ui-monospace, monospace; }
.cd-top h1 { margin: 2px 0 0; font-size: clamp(1.5rem, 3.5vw, 2.2rem); letter-spacing: -0.03em; line-height: 1.05; }
.cd-cta { padding: 9px 16px; border: 1px solid var(--accent); border-radius: 6px; color: var(--ink); text-decoration: none; font-weight: 600; font-size: 0.9rem; }
.cd-cta kbd { font-family: ui-monospace, monospace; color: var(--accent); margin-left: 4px; }
.cd-radio { position: absolute; opacity: 0; pointer-events: none; }
.cd-bar { display: flex; flex-wrap: wrap; gap: 8px; border-bottom: 1px solid #27272A; padding-bottom: 12px; }
.cd-bar label { cursor: pointer; padding: 7px 14px; border-radius: 6px; font-family: ui-monospace, monospace; font-size: 0.82rem; color: var(--muted); border: 1px solid transparent; }
#cd-t1:checked ~ .cd-bar label[for="cd-t1"],
#cd-t2:checked ~ .cd-bar label[for="cd-t2"],
#cd-t3:checked ~ .cd-bar label[for="cd-t3"] { color: var(--ink); background: var(--surface); border-color: #3F3F46; }
.cd-panel { display: none; padding-top: 20px; }
#cd-t1:checked ~ .cd-p1, #cd-t2:checked ~ .cd-p2, #cd-t3:checked ~ .cd-p3 { display: block; }
.cd-lead { margin: 0 0 18px; max-width: 62ch; color: var(--muted); }
.cd-specs { margin: 0; display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }
.cd-specs div { padding: 14px; background: var(--surface); border: 1px solid #27272A; border-radius: 8px; }
.cd-specs dt { font-size: 0.72rem; text-transform: uppercase; letter-spacing: 0.08em; color: var(--muted); }
.cd-specs dd { margin: 6px 0 0; font-weight: 700; display: grid; gap: 8px; }
.cd-specs meter { width: 100%; height: 8px; }
.cd-links { list-style: none; margin: 0; padding: 0; border-top: 1px solid #27272A; }
.cd-links a { display: flex; justify-content: space-between; padding: 14px 4px; border-bottom: 1px solid #27272A; color: var(--ink); text-decoration: none; font-weight: 600; }
.cd-links mark { background: color-mix(in srgb, var(--accent) 22%, transparent); color: var(--accent); padding: 2px 8px; border-radius: 4px; font-size: 0.78rem; }
@media (max-width: 768px) { .cd-specs { grid-template-columns: 1fr; } }
```

### Pattern C · Horizontal Scroll-Snap Lookbook & R2 Video Reel (`Axes: 4 + 9 + 14 + 18 + 21`)
Split visual monograph pairing R2 `/m/{id}` imagery, `<video controls playsinline preload="metadata" poster="/m/{id}">`, and `scroll-snap-type: x mandatory` horizontal gallery shelf.

```html
<!-- HTML -->
<article class="lb-grid">
  <section class="lb-intro">
    <p class="lb-kicker">AUTUMN ARCHIVE · CERAMICS</p>
    <h1>Sera Atelier</h1>
    <p class="lb-copy">Wheel-thrown stoneware fired in wood kilns across Eskisehir. Direct studio drops only.</p>
    <nav class="lb-nav">
      <a class="lb-btn" href="https://nodly.link/sera0001" data-nodly-track="shop_drop">Shop Drop 09</a>
      <a href="https://nodly.link/sera0002" data-nodly-track="stockists">Stockists</a>
    </nav>
  </section>

  <section class="lb-gallery">
    <div class="lb-strip" role="region" aria-label="Lookbook gallery">
      <figure><img src="/m/1873311642018807101" alt="Kiln stoneware pitcher" loading="eager"><figcaption>01 · Ash-glaze pitcher (24 cm)</figcaption></figure>
      <figure><img src="/m/1873311642018807102" alt="Matte basalt tea bowl" loading="lazy"><figcaption>02 · Basalt chawan set</figcaption></figure>
      <figure><video controls playsinline preload="metadata" poster="/m/1873311642018807101" src="/m/1873311642018807201"></video><figcaption>03 · Kiln firing reel (00:38)</figcaption></figure>
    </div>
  </section>
</article>
```

```css
/* CSS */
:root { --bg: #F6F3EC; --surface: #ECE7DC; --ink: #102A20; --muted: #4C6358; --accent: #B45309; }
#nodly-custom-stage { background: var(--bg); color: var(--ink); font: 16px/1.6 Georgia, "Iowan Old Style", serif; overflow-x: clip; }
.lb-grid { max-width: 1180px; margin: 0 auto; padding: clamp(24px, 5vw, 60px) 20px; display: grid; grid-template-columns: minmax(260px, 380px) minmax(0, 1fr); gap: 40px; align-items: center; }
.lb-kicker { margin: 0 0 8px; font: 600 0.72rem/1.2 system-ui, sans-serif; letter-spacing: 0.08em; text-transform: uppercase; color: var(--accent); }
.lb-intro h1 { margin: 0 0 12px; font-size: clamp(2.1rem, 4.5vw, 3.2rem); letter-spacing: -0.03em; line-height: 1.05; font-weight: 400; }
.lb-copy { margin: 0 0 22px; color: var(--muted); max-width: 62ch; font-family: system-ui, sans-serif; }
.lb-nav { display: flex; flex-wrap: wrap; align-items: center; gap: 16px; font-family: system-ui, sans-serif; }
.lb-btn { padding: 10px 18px; border-radius: 8px; background: var(--ink); color: var(--bg); text-decoration: none; font-weight: 600; font-size: 0.92rem; }
.lb-btn:hover { background: var(--accent); }
.lb-nav a:not(.lb-btn) { color: var(--ink); text-underline-offset: 4px; font-size: 0.92rem; }
.lb-strip { display: grid; grid-auto-flow: column; grid-auto-columns: minmax(270px, 78%); gap: 16px; overflow-x: auto; scroll-snap-type: x mandatory; padding-bottom: 10px; }
.lb-strip figure { margin: 0; scroll-snap-align: start; background: var(--surface); border: 1px solid color-mix(in srgb, var(--ink) 14%, transparent); border-radius: 10px; overflow: hidden; }
.lb-strip img, .lb-strip video { width: 100%; aspect-ratio: 4/5; object-fit: cover; display: block; border-radius: 0; }
.lb-strip figcaption { padding: 10px 14px; font: 500 0.82rem/1.4 system-ui, sans-serif; color: var(--muted); }
@media (max-width: 768px) { .lb-grid { grid-template-columns: 1fr; gap: 28px; } }
```
