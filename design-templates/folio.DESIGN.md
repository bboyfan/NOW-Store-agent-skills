---
name: "folio"
archetype: "Calm Paper Catalogue"
density: "airy"
design_set_defaults:
  colors:
    background: "#ffffff"
    text: "#23342c"
    mutedText: "#6b756e"
    tile: "#f5f0e6"
    surface: "#ffffff"
    border: "#e5ded2"
    actionBackground: "#244c3a"
    actionText: "#f7f4ec"
    badge: "#3f5a48"
    badgeText: "#ffffff"
    footerBackground: "#f5f0e6"
    footerText: "#23342c"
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
      h2: "1.75rem"
      h3: "1.25rem"
      body: "1rem"
      caption: "0.75rem"
invariants:
  max_width: "1360px"
  gutter: { desktop: "40px", mobile: "20px" }
  breakpoints: { mobile_max: "749px", tablet_max: "989px", listing_2col_max: "1099px" }
  radius: { panel: "0px", card: "0px", control: "0px", badge: "0px" }
  elevation: "flat"
  motion: { ease: "cubic-bezier(0.25, 0.8, 0.25, 1)", duration: "180ms–260ms" }
---

# Folio — Design Specification

Folio is a calm, editorial retail catalogue built for stationery, paper goods, print studios, and considered everyday objects. Product photography supplies the color; the surrounding interface reads like printed catalogue pages on crisp white and warm paper fields, anchored by deep forest-green actions and sharp `0px` corners.

## 1. Visual Character & Restraint

- **Catalogue clarity:** White canvas holds primary browsing and product media; warm paper (`tile`) quietly separates secondary contexts such as the footer, summary blocks, announcement strip, and image placeholders.
- **Printed editorial hierarchy:** Generous `Noto Serif TC` titles pair with small, wide-tracked labels (`0.6875rem`–`0.8125rem`) that behave like printed captions.
- **Deliberate restraints:**
  - Every corner is `0px` (`--c-radius: 0px`)—no rounded buttons, cards, or inputs (circular exceptions are strictly semantic radio/star indicators).
  - Cards have no outer border or drop shadow; hierarchy comes from whitespace (`56px 28px` desktop grid gaps) and hairline dividers (`1px solid var(--c-line)`).
  - Surfaces stay flat; only the scrolled sticky header and open side drawers cast a faint edge separation.
  - Only the primary commitment action (`Add to Cart`, `Checkout`) uses a solid filled block (`actionBackground`).

## 2. Color & Typography Rules

- **Color roles:** Deep green-ink (`#23342c`) carries headings, prices, and interactive links; muted grey-green (`#6b756e`) carries prose and captions; `badge` (`#3f5a48`) marks sale labels, active tabs, cart count, and focus outlines (`2px` solid, `3px` offset). Theme-private feedback tones remain muted (`--c-error: #8f3a2c`, `--c-ok: #2f6b45`).
- **Typography:**
  - Headings (`h1`–`h4`): `Noto Serif TC`, weight `500`, `line-height: 1.25`, `letter-spacing: 0.01em` (mobile scales `h1` by `0.72` and `h2` by `0.88` at `<= 749px`).
  - Body: `Noto Sans TC`, `1rem` (`0.9375rem` on `<= 749px`), generous `line-height: 1.75`, `letter-spacing: 0.01em`, reading prose capped around `58ch` on ledes.
  - Captions & eyebrows: `0.6875rem`–`0.75rem`, `letter-spacing: 0.12em–0.2em`; never apply negative tracking to Traditional Chinese copy.
  - Numerals: apply `font-variant-numeric: tabular-nums; white-space: nowrap` to prices, counts, and review metrics.

## 3. Component Grammar

- **Buttons (`.folio-btn`):** Square `0px` radius, `min-height: 52px`, `padding: 0 30px`, `0.8125rem`, weight `500`, `letter-spacing: 0.16em`; small variant `min-height: 40px`, `padding: 0 18px`, `0.75rem`. Solid hover shifts to `badge`; outline hover fills `actionBackground` with `actionText`; disabled drops to `opacity: 0.42`.
- **Steppers & Inputs:** Steppers are square `44px` columns (`34px` in cart drawer); inputs use `0px` radius, hairline border, and a `3px` tinted `badge` focus ring (except listing search, which uses border-only focus).
- **Chips & Badges:** Square `0px` option tiles (`min-height: 42px`, `padding: 0 18px`); sale and sold-out badges are sharp rectangular tags (`soldout` uses ink on canvas).
- **Motion:** Gentle `1.025x` card image zoom and secondary image crossfade on `@media (hover: hover)`, `180ms`–`260ms` drawer slides (`width: min(440px, 100vw)`). Disabled under `prefers-reduced-motion: reduce`.

## 4. Storefront Surfaces

- **Header & Mini Cart:** Optional warm-paper announcement strip (`7px` vertical padding, `0.6875rem`), then a 3-column utility bar (`1fr auto 1fr`) with centered wordmark/logo (`48px` default desktop logo height) and right-aligned member/cart actions, plus centered primary navigation below. Collapses at `<= 989px` (`36px` toggle + centered brand + actions). Right-side Mini Cart drawer (`max 440px`) displays `84px` square thumbnails and a warm-paper summary footer.
- **Product Listing & Card:** Left-aligned serif heading, optional text-only category rail (no invented category thumbnails), and a `216px` left filter/sort rail (`899px` and below collapses into a responsive multi-column bar above the grid). Grid runs `3 cols` on wide desktop (`56px 28px` gap), `2 cols` at `<= 1099px`, and `34px 14px` gap on `<= 749px`. Cards feature a `1:1` `tile` media frame, centered serif title, tabular price, option count, and single-variant Quick Add (`min-height: 34px`).
- **Product Detail (PDP) & Mobile Dock:** Desktop splits `1.35fr` media column against a sticky `0.85fr` (`min 340px`, centered `max-width: 460px`) buy column with generous `clamp(32px, 5vw, 88px)` gap. Media leads with a `4:5` portrait main frame over a `2-col` `1:1` detail grid (`3:2` full-span if only one extra image). Buy column stacks centered title, price, left-aligned description, centered option chips/quantity stepper, full-width green CTA, and underlined description/details tabs. Reviews sit below in a `0.8fr : 2fr` grid (`<= 989px` stacks `1fr` and reveals a fixed bottom `folio-dock`).
- **Blog, Cart, Member & Footer:** Blog uses a `3fr : 2fr` lead panel with warm paper copy and `max-height: 440px` cover; articles read in a clean centered column. Footer renders on warm paper (`footerBackground`) with a `1.4fr` brand story column + auto-fit link columns, collapsing to `1fr` disclosures at `<= 749px`. Authored Page Builder blocks inherit `@layer now-theme` square buttons/inputs without `!important`.

## 5. Content Resilience & Merchant Editor

- **Content adaptation:** Product card titles clamp cleanly (`overflow-wrap: anywhere`), while prices stay `nowrap` inside wrapping flex rows. Missing product images show centered quiet typography on `tile` (`#f5f0e6`); missing tabs, reviews, or brand stories omit cleanly without filler.
- **Merchant editor (`editor.ts` / `authoring.ts`):**
  - Color groups: 文字與背景 (`background`, `text`, `mutedText`), 區塊與邊框 (`tile`, `surface`, `border`), 主要按鈕 (`actionBackground`, `actionText`), 標記與選取 (`badge`, `badgeText`), 頁尾 (`footerBackground`, `footerText`).
  - Header controls: `announcement`, `brand` (`logoHeight` 20–80px, default 48px), `behavior` (`sticky`), `navigation` (`primary`).
  - Footer controls: `brandStory`, `channels` (`showContact`, `showSocial`), `copyright` (`legalLinks`, `copyrightText`), `footerLinks` (`footer`).

## 6. Do's, Don'ts & Contract Boundaries

- **Do:** Keep `0px` corners across all commerce controls and media tiles; keep browsing left-aligned and the PDP buy column centered; let photography bring warmth and color.
- **Don't:** Do not add boxed borders/shadows around product cards, circular pills for variant chips, or decorative icons in category links.
- **Contract honesty:** Render only facts provided by `@now-store/theme-contract`. No wishlists, predictive search, coupon inputs, shipping-progress meters, or fabricated category thumbnails/testimonials.
