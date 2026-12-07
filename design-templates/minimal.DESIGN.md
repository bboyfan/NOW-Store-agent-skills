---
name: "minimal"
archetype: "Photography-First Lookbook"
density: "airy"
design_set_defaults:
  colors:
    background: "#fefefe"
    text: "#171717"
    mutedText: "#6f6f6f"
    tile: "#f0f0f0"
    surface: "#f7f7f7"
    border: "#e6e6e6"
    actionBackground: "#000000"
    actionText: "#ffffff"
    badge: "#171717"
    badgeText: "#ffffff"
    footerBackground: "#fefefe"
    footerText: "#171717"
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
    headingFontId: "inter"
    bodyFontId: "noto-sans-tc"
    scale:
      h1: "2rem"
      h2: "1.5rem"
      h3: "1rem"
      body: "0.875rem"
      caption: "0.75rem"
invariants:
  max_width: "1440px"
  gutter: { desktop: "32px", mobile: "12px" }
  breakpoints: { mobile_max: "749px", tablet_max: "989px", listing_step_max: "1199px" }
  radius: { panel: "32px (24px mobile)", card: "20px", control: "12px", pill: "999px" }
  elevation: "single-hover-tier"
  motion: { ease: "cubic-bezier(0.3, 0, 0, 1)", duration: "160ms–280ms" }
---

# Minimal — Design Specification

Minimal is a quiet, photography-led fashion and lifestyle lookbook theme built around almost-pure white space (`#fefefe`), generous `32px`-rounded media panels, compact `12px–14px` typography, and high-contrast pure black pill actions (`#000000`). Visual weight comes from image scale rather than oversized headlines or decorative chrome.

## 1. Visual Character & Restraint

- **Photography carries the weight:** Almost nothing competes with the product image. Cards are unbordered `4:5` soft-corner windows (`32px` desktop, `24px` mobile) sitting directly on the off-white page floor.
- **Quiet type scale:** Body defaults to `0.875rem` (`14px`) and card metadata drops to `0.75rem` (`12px`), letting large media blocks dictate visual rhythm without shouting headlines.
- **Deliberate restraints:**
  - Strictly monochromatic baseline: `#fefefe` canvas, `#f0f0f0` / `#f7f7f7` soft greys, `#171717` ink, and `#000000` reserved exclusively for primary actions and active selections.
  - Zero card borders and zero ambient box-shadows across the page; subtle depth appears only on blurred dropdown mega-panels, active gallery pills, and the floating mobile pill dock (`0 8px 28px -12px rgba(0, 0, 0, 0.28)`).
  - Soft geometry everywhere: `32px` media/buybox panels, `20px` cards, `12px` form inputs, and `999px` pill buttons, variant circles, and chips.

## 2. Color & Typography Rules

- **Color roles:** Ink (`#171717`) handles titles, active chips, and links; `--m-body` derives an `88%` ink blend against `#fefefe` for comfortable reading; `mutedText` (`#6f6f6f`) carries prices and secondary labels; `tile` (`#f0f0f0`) fills image backdrops, cart summary cards, and the PDP buy box; `surface` (`#f7f7f7`) fills inputs and review cards. Theme-private statuses (`--m-error: #b42318`, `--m-ok: #18794e`) only appear on stock dots and validation notices.
- **Typography:**
  - Headings (`h1`–`h4`): `Inter` + fallback to `Noto Sans TC`, weight `400`, `line-height: 1.2`, modest `h1: 2rem` (`1.6rem` on `<= 749px`) and `h3: 1rem / 600`.
  - Body & UI: `Noto Sans TC` / clean grotesk at `0.875rem` (`14px`), `line-height: 1.55`, subtle `-0.005em` global tracking (`0` on `.minimal-pdp-title` so mixed Traditional Chinese + Latin product names stay crisp).
  - Metadata & Prices: `--m-small: 0.75rem` (`12px`); tabular figures on stepper counts and cart badges.

## 3. Component Grammar

- **Buttons (`.minimal-btn`):** Pill (`999px`), `min-height: 48px`, `padding: 0 28px`, `0.875rem`, weight `500`; PDP solid CTA rises to `52px`; small variant `min-height: 36px`, `padding: 0 16px`, `0.75rem`; outline uses `--m-line-strong` and darkens border to ink on hover; ghost uses underlined link text. Disabled drops to `opacity: 0.32`.
- **Floating Inputs & Steppers:** Inputs use `surface` (`#f7f7f7`) fill, `min-height: 55px`, `12px` radius (`--m-radius-sm`), transitioning border to ink on focus. Steppers are `999px` pills (`40px` height inside PDP buy box; `32px` in drawers).
- **Variant Circles & Badges:** PDP variant buttons are `40px` minimum circles/pills (`700` weight, `12px`), `1px` border on canvas, inverting to solid `#000000` when selected. Card status badges float bottom-center (`bottom: 16px`, `80%` canvas backdrop, `999px` pill, `0.6875rem`).
- **Motion:** Slow `900ms` `cubic-bezier(0.3, 0, 0, 1)` card image hover scale (`1.025x`) with `500ms` secondary image crossfade; `280ms` vertical gallery segment expansion and dock slide. Disabled under `prefers-reduced-motion: reduce`.

## 4. Storefront Surfaces

- **Header & Mini Cart:** Optional centered `0.6875rem` announcement line above a `68px` (`56px` at `<= 989px`) 3-column bar: left-aligned text nav (`mega` blur dropdown at `92%` surface + `blur(18px)`), centered wordmark/logo (`34px` default height), and right-aligned member + `購物袋 (n)` text triggers. Mini Cart drawer renders `88px` `1:1` rounded thumbs (`12px` radius) and a `20px`-rounded `tile` summary footer.
- **Product Listing & Card:** Centered compact page header, rounded pill category tabs, and product grid: `5 cols` (`4 cols` when filter sidebar is present) on desktop, stepping to `4 cols` / `3 cols` at `<= 1199px` and `2 cols` on mobile (`--m-gutter: 12px`, `--m-gap: 12px`). Each card shows a `4:5` `32px`-rounded frame with a single baseline metadata row below: bold `12px` title left (`flex` baseline), muted `12px` price right, and optional Quick Add below.
- **Product Detail (PDP) & Mobile Dock:** Desktop splits `1fr` gallery against `minmax(320px, 400px)` sticky right column (`16px` gap). Gallery is a horizontal snap carousel (`4:3` desktop, `4:5` mobile `<= 989px`) with a left-edge vertical dot/segment progress indicator and a bottom-center blurred glass pill switcher (`01 02 …`). Right column pairs inline title + price, description, and a `32px`-rounded `tile` buy box (`24px` padding, `16px` mobile). At `<= 989px`, description reorders above the title/price hairline (`order: 1`), and scrolling past the buy box reveals a floating `999px` pill `minimal-dock` (`12px` inset). Accordions, reviews (`max-width: 560px` centered column), and `3rem` score lead sit below.
- **Blog, Account & Footer:** Blog uses a `3fr : 2fr` lead block (`tile` copy panel) and `3-col` `4:3` cards; auth centers inside `400px–440px` width. Footer is a single `48px` minimal rail (left nav/social links, `6px` center ink dot, right legal + copyright) that stacks centered at `<= 749px`; optional brand story row only renders if authored.

## 5. Content Resilience & Merchant Editor

- **Content adaptation:** Card titles wrap (`overflow-wrap: anywhere`) against `whitespace: nowrap` prices so long Traditional Chinese product names never squash prices. Empty gallery slots show quiet `2.5rem`–`4rem` fallback initials on `#f0f0f0`. Mobile text inputs enforce `font-size: 16px` (`<= 767px`) to prevent iOS zoom.
- **Merchant editor (`editor.ts` / `authoring.ts`):**
  - Color groups: 文字與背景 (`background`, `text`, `mutedText`), 區塊與邊框 (`tile`, `surface`, `border`), 主要按鈕 (`actionBackground`, `actionText`), 商品標籤 (`badge`, `badgeText`), 頁尾 (`footerBackground`, `footerText`).
  - Header controls: `announcement` (dismissible), `brand` (`logoHeight` 20–80px, default 34px), `behavior` (`sticky`), `navigation` (`primary`).
  - Footer controls: `brandStory` (empty by default so footer renders as a pure rail), `channels`, `copyright`, `footerLinks` (`footer`).

## 6. Do's, Don'ts & Contract Boundaries

- **Do:** Keep `32px` media corners, `999px` pills, and quiet `12px–14px` metadata hierarchy; use numeric gallery pill labels (`01`, `02`) rather than invented captions.
- **Don't:** Do not blow up card titles above `14px`, add heavy shadows/borders to cards, or render empty footer story blocks when the merchant leaves `brandStory` blank.
- **Contract honesty:** Render only facts provided by `@now-store/theme-contract`. No video hero players, model-named image captions, newsletters, size guides, currency switchers, or predictive search.
