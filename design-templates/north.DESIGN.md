---
name: "north"
archetype: "Modular Hardware System"
density: "balanced"
design_set_defaults:
  colors:
    background: "#f2f2f2"
    text: "#0a0a0a"
    mutedText: "#5c5d5d"
    tile: "#e7e7e7"
    surface: "#ffffff"
    border: "#d9dada"
    actionBackground: "#0a0a0a"
    actionText: "#ffffff"
    badge: "#d71921"
    badgeText: "#ffffff"
    footerBackground: "#050505"
    footerText: "#ffffff"
  host_color_roles:
    primary: "actionBackground"
    onPrimary: "actionText"
    accent: "badge"
    onAccent: "badgeText"
    background: "background"
    surface: "surface"
    text: "text"
    muted: "mutedText"
    border: "border"
  typography:
    headingFontId: "noto-serif-tc"
    bodyFontId: "noto-sans-tc"
    scale:
      h1: "3rem"
      h2: "2rem"
      h3: "1.25rem"
      body: "1rem"
      caption: "0.75rem"
invariants:
  max_width: "1440px"
  gutter: { desktop: "32px", mobile: "16px" }
  edge_inset: "8px"
  breakpoints: { mobile_max: "749px", tablet_max: "989px", listing_4col_max: "1279px" }
  radius: { panel: "8px", card: "8px", control: "6px", chip: "4px" }
  elevation: "floating-glass"
  motion: { ease: "cubic-bezier(0.2, 0, 0, 1)", duration: "160ms–320ms" }
---

# North — Design Specification

North is an industrial, modular storefront built for hardware, electronics, objects, and design-driven technical goods. Every interactive group sits inside a crisp white rounded panel (`#ffffff`) floating over a cool light-grey canvas (`#f2f2f2`), articulated through three distinct typographic voices: serif for names, monospace for facts, and a CSS dot-matrix treatment for structural signals.

## 1. Visual Character & Restraint

- **Grey field, white objects:** The canvas (`#f2f2f2`) acts as an exposed blueprint tray; product media (`tile` `#e7e7e7` with a `16px` micro dot grid), PDP buy panels, and floating glass capsules (`80%` surface + `backdrop-filter: blur(18px)`) sit on top with `8px` edge insets (`--n-edge`).
- **Three voices, zero ambiguity:** Display serif names carry editorial warmth, uppercase monospace labels communicate prices and metadata, and CSS-masked dot-matrix numerals/titles deliver signature hardware signals.
- **Deliberate restraints:**
  - Strict palette discipline: cool grey, pure white, near-black ink, a pure black footer (`#050505`), and a single red signal (`#d71921`) used exclusively for sale tags, active dots, and the announcement dot.
  - No box borders around product cards in the grid; tiles sit cleanly on the grey canvas.
  - Floating glass (`blur(18px) saturate(1.3)`) is reserved strictly for chrome: the top header capsule, listing refine capsule, and mobile PDP dock.
  - Header wrapper never blurs or transforms itself—only its inner capsule blurs—so fixed drawers remain unclipped.

## 2. Color & Typography Rules

- **Color roles:** Ink (`#0a0a0a`) owns headings, prices, and primary CTAs; muted grey (`#5c5d5d`) carries secondary prose and table labels; `--n-field` (`ink 6%` over `surface`) forms input fills, steppers, and option tiles. Theme-private statuses (`--n-error: #c4161c`, `--n-ok: #1f7a3d`) stay out of merchant color controls.
- **Three typographic registers:**
  - **Display & Headings (`.north-h1`, `.north-lede`):** Merchant heading font (`Noto Serif TC`), light-to-regular weights (`400`, ledes `300`), `line-height: 1.12` (`1.35` on ledes), subtle `-0.01em` tracking on Latin/display titles—keep `letter-spacing >= 0` on dense Traditional Chinese prose (`line-height: 1.6`).
  - **System Monospace (`.north-label`, `.north-fine`):** System mono stack at `0.6875rem` (`11px`), uppercase, `letter-spacing: 0.08em`, used for prices, buttons, breadcrumbs, cart counts `(n)`, and meta.
  - **Dot-Matrix Signal (`.north-dot`):** Bold monospace glyphs masked via `radial-gradient(circle, #000 52%, transparent 58%)` at `max(2.5px, 0.1em)` grid cells (effect only, never an external webfont). Used on page titles, fallback wordmarks, empty-state numerals (`5rem`), and footer index links.
  - **Tabular numerals:** Mandatory on cart counts, steppers, and prices.

## 3. Component Grammar

- **Buttons (`.north-btn`):** `min-height: 48px`, `padding: 0 24px`, `border-radius: 6px`, monospace `0.75rem`, uppercase, `letter-spacing: 0.1em`; small variant `min-height: 36px`, `padding: 0 14px`. Solid dims to `opacity: 0.86` on hover; outline inverts to solid ink on hover; disabled drops to `0.35`.
- **Floating-Label Inputs & Steppers:** Inputs use `--n-field` fill, `min-height: 52px` (`140px` textareas), `4px` radius (`--n-radius-sm`), borderless at rest with `1px solid var(--n-ink)` + `surface` fill on focus. Steppers are `--n-field` blocks (`48px` height, `44px` buttons).
- **Chips, Pills & Badges:** Option/filter chips (`min-height: 30px`, `4px` radius, `1px` border) invert to ink when active. Sale badges sit `8px` from top-left (`5px 7px` padding, `0.625rem` mono uppercase).
- **Drawers & Capsules:** Top capsule (`max-width: 640px`, `min-height: 52px`, `8px` radius) opens a cascading drill-down menu panel right beneath itself (`calc(100% + 6px)`). Mini Cart drawer (`width: min(420px, calc(100vw - 16px))`) floats `8px` inset from all viewport edges.
- **Motion:** Crisp `160ms`–`320ms` `cubic-bezier(0.2, 0, 0, 1)` transitions; optional `@supports (animation-timeline: view())` `16px` vertical reveal on `.north-rise`; everything disabled under `prefers-reduced-motion: reduce`.

## 4. Storefront Surfaces

- **Header & Mini Cart:** Optional mono announcement strip collapses when scrolled; sticky `640px` glass capsule houses drill-down menu button left, centered logo (`30px` default height) or `.north-dot` store name, and member + `(n)` cart trigger right. On home (`[data-storefront-page="home"]`), the header collapses to `height: 0` and overlays full-bleed opening media.
- **Product Listing & Card:** Dot-matrix `H1`, serif lede (`300`), horizontal scrollable category rail chips, and a `5-col` desktop grid (`48px 24px` gap) stepping down `4-col` (`<= 1279px` / container), `3-col` (`<= 989px`), `2-col` (`<= 749px`). Cards center serif title and mono price under a `1:1` dot-grid `tile` frame; single-variant Quick Add appears cleanly on hover/focus (`>= 990px`). A viewport-fixed bottom glass `Refine` capsule (`min(576px, calc(100vw - 16px))`) opens the search/sort sheet.
- **Product Detail (PDP) & Mobile Dock:** Desktop splits `7fr` `1:1` stacked gallery tiles (`8px` gap) against a sticky `5fr` (`min 360px`) white surface buy card (`32px` padding). Mobile (`<= 989px`) stacks `1fr`, switches gallery to swipeable edge-bleed slides, and slides in a fixed `8px`-inset glass `north-dock` with dot-free title, mono price, and CTA. Reviews and specs sit in rounded white panels below.
- **Blog, Cart & Footer:** Blog uses a `3fr : 2fr` lead block (`16:10` image + `tile` copy card) and `3-col` `4:3` cards (`2-col` `<= 989px`, `1-col` `<= 749px`); articles cap reading width at `726px`. Footer inverts to `#050505` with the first link group displayed as a giant centered `.north-dot` index above remaining link columns, brand story, and mono legal rail.

## 5. Content Resilience & Merchant Editor

- **Content adaptation:** Display headings and card titles wrap cleanly (`overflow-wrap: anywhere`) without breaking fixed `8px`-inset chrome. Missing product photos show centered `3rem` (`5rem` on PDP) bold mono initials over the `16px` dot-grid tile. Empty cart shows a large `5rem` dot-matrix `"0"` with serif prompt and solid button.
- **Merchant editor (`editor.ts` / `authoring.ts`):**
  - Color groups: 文字與背景 (`background`, `text`, `mutedText`), 區塊與邊框 (`tile`, `surface`, `border`), 主要按鈕 (`actionBackground`, `actionText`), 商品標籤 (`badge`, `badgeText`), 頁尾 (`footerBackground`, `footerText`).
  - Header controls: `announcement` (with dismissible toggle), `brand` (`logoHeight` 20–80px, default 30px), `behavior` (`sticky`), `navigation` (`primary` drill-down).
  - Footer controls: `brandStory`, `channels`, `copyright`, `footerLinks` (`footer` — first group rendered as the dot-matrix index).

## 6. Do's, Don'ts & Contract Boundaries

- **Do:** Keep white surface panels nested inside the `#f2f2f2` canvas with `8px` radius and `8px` edge insets; keep glass blur strictly on floating chrome; keep metadata in uppercase monospace.
- **Don't:** Do not convert the drill-down capsule menu into a wide mega-menu, replace `.north-dot` with external icon/dot webfonts, or leak red `#d71921` onto primary CTAs.
- **Contract honesty:** Render only facts provided by `@now-store/theme-contract`. Do not invent store locators, newsletters, predictive search, color swatches, comparison tables, or unbacked PDP story videos.
