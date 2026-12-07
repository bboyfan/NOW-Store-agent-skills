# NOW Storefront Theme — `DESIGN.md` Sample Template

> **How to use this template:** Copy everything from the YAML frontmatter below (`---`) into your Theme package as `DESIGN.md` (or `design.md`). Fill in your palette, typography, measured geometry, and surface composition decisions *before* writing components or CSS. Keep the document concise (roughly 150–220 lines): write rules that prevent an AI coding agent from guessing wrong, and remove placeholder comments before publishing.

```markdown
---
name: "<theme-id>"
archetype: "<2–5 word style archetype, e.g. Calm Paper Catalogue>"
density: "<compact | balanced | airy>"

# Merchant-editable defaults exposed via ThemeEditorDefinitionV1 (`--ds-color-<roleId>`)
# and DesignSetV3.typography. Themes declare their own color role IDs in `editor.ts` and
# map them through `manifest.campaignColorRoles` and `manifest.hostColorRoles`.
design_set_defaults:
  colors:
    background: "#ffffff"         # Page floor (--ds-color-background)
    text: "#171717"               # Primary ink for titles and prices (--ds-color-text)
    mutedText: "#666666"          # Body copy, captions, metadata (--ds-color-mutedText)
    tile: "#f3f3f3"               # Image placeholders and secondary panels (--ds-color-tile)
    surface: "#ffffff"            # Cards, inputs, drawers, popovers (--ds-color-surface)
    border: "#e5e5e5"             # Hairlines and quiet dividers (--ds-color-border)
    actionBackground: "#171717"   # Primary CTA fill (--ds-color-actionBackground)
    actionText: "#ffffff"         # Primary CTA foreground (--ds-color-actionText)
    badge: "#171717"              # Status tags, counts, active indicators (--ds-color-badge)
    badgeText: "#ffffff"          # Status tag foreground (--ds-color-badgeText)
    footerBackground: "#f5f5f5"   # Closing band background (--ds-color-footerBackground)
    footerText: "#171717"         # Closing band foreground (--ds-color-footerText)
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
    headingFontId: "<catalog-font-id>"  # e.g. noto-serif-tc | inter | outfit
    bodyFontId: "<catalog-font-id>"     # e.g. noto-sans-tc | noto-serif-tc
    scale:
      h1: "2.5rem"
      h2: "1.75rem"
      h3: "1.125rem"
      body: "1rem"
      caption: "0.75rem"

# Theme-owned visual grammar that persists even when merchants customize colors or fonts
invariants:
  max_width: "1360px"
  gutter: { desktop: "32px", mobile: "16px" }
  breakpoints: { mobile_max: "749px", tablet_max: "989px" }
  radius: { panel: "0px", card: "0px", control: "0px", pill: "999px" }
  elevation: "<flat | single-hover-tier | floating-glass>"
  motion: { ease: "cubic-bezier(0.25, 0.8, 0.25, 1)", duration: "180ms" }
---

# <Theme Name> — Design Specification

One-paragraph positioning summary: who this Theme serves (catalog type, price point, visual temperament), what carries the hierarchy (photography, typography, rules, or negative space), and the single defining signature a shopper notices within three seconds.

## 1. Visual Character & Restraint

- **Core posture:** Describe how surface, imagery, and typography divide visual responsibility.
- **Hierarchy driver:** State what creates emphasis (e.g., portrait scale contrast vs. small quiet type, or floating white panels on a grey field).
- **Deliberate restraints (what this Theme avoids):**
  - Specify shadow caps (e.g., flat everywhere except sticky header / drawer separation).
  - Specify accent discipline (e.g., accent appears only on tags, active state, and cart count—never full panels).
  - Specify border/card discipline (e.g., borderless image-first cards vs. shared-rule grid cells).

## 2. Color & Typography Rules

- **Semantic color usage:** Clarify any non-obvious role pairings (such as `tile` vs. `surface`, derived `--*-error` / `--*-ok` status tones, and contrast expectations against white or tinted backgrounds).
- **Type roles & scale:** Separate heading voice, body reading voice, and small metadata/price labels.
- **Traditional Chinese + Latin typography:**
  - Never copy tight negative Latin letter-spacing onto Traditional Chinese prose or headings (`letter-spacing >= 0em` for CJK body/headings; positive tracking only on uppercase Latin or small labels).
  - Keep CJK body line-height readable (`1.55–1.85`) and title line-height between `1.12–1.35`.
  - Apply `font-variant-numeric: tabular-nums` on prices, quantities, ratings, and cart counts.

## 3. Component Grammar

Define exact measured baselines so generated UI matches on the first pass:

- **Buttons:** Primary, secondary/outline, small, and disabled treatment (`min-height`, horizontal padding, `border-radius`, font size/weight/tracking, hover behavior behind `@media (hover: hover)`).
- **Inputs, Steppers & Option Selectors:** Control height (`44px–55px`), border/fill style, focus-visible ring (`2px` outline + offset), and active vs. unavailable option states.
- **Badges & Pills:** Placement, max density, radius, and whether badges sit over media or inline with metadata.
- **Drawers & Overlays:** Edge treatment, max width, backdrop scrim, and scroll-lock behavior without transforming ancestor containers.
- **Motion:** Transition durations, easing, hover micro-motion, and complete disablement under `prefers-reduced-motion: reduce`.

## 4. Storefront Surfaces

Document composition rules for every core Storefront surface (only specify where layout, order, or density differs):

- **Header & Mini Cart:** Announcement bar behavior, header column layout (e.g., left nav / centered wordmark / right actions, or floating capsule), mobile drawer trigger, and Mini Cart summary layout.
- **Product Listing & Product Card:** Desktop/tablet/mobile grid column counts, sidebar vs. top filter/refine pattern, image aspect ratio, card metadata order (title, price, option count), secondary-image hover swap, and Quick Add eligibility gating.
- **Product Detail (PDP) & Mobile Purchase Dock:** Desktop media-to-buy column ratio (e.g., `1.35fr : 0.85fr` or `7fr : 5fr`), gallery layout (vertical grid vs. snap carousel), sticky buy panel alignment, tabs/accordions, review breakdown, and mobile sticky purchase dock breakpoint (`<= 989px`).
- **Cart, Member & Account:** Table-to-card mobile collapse, summary block placement, and auth/member form containment.
- **Blog, Footer & Page Builder:** Lead post + article grid ratios, prose column width, footer column/rail collapse on narrow screens, and `@layer now-theme` baseline inheritance for authored commerce parts without `!important`.

## 5. Content Resilience & Merchant Editor

- **Mixed scripts & long strings:** Wrapping behavior (`overflow-wrap: anywhere`), clamping rules, and button/price non-wrapping safeguards (`min-width: 0`).
- **Missing or sparse assets:** Placeholder tile proportions, omitted optional sections (empty brand story or missing secondary image), and zero fabricated metrics/imagery.
- **Merchant editor contract:** List the editable color groups (`editor.ts`), header controls (announcement, brand/logo height, sticky toggle), footer controls (brand story, contact/social toggles, legal/copyright), and preserved navigation slots (`primary`, `footer`).

## 6. Do's, Don'ts & Contract Boundaries

- **Do:**
  - Keep Theme-owned geometry, grid ratios, and restraint rules intact when Design Set colors or fonts change.
  - Test long Traditional Chinese product names, single-image galleries, and zero-review states.
- **Don't:**
  - Do not add unrequested search inputs, gradient hero overlays, card drop-shadows, or mismatched border radii.
  - Do not copy external brand logos, proprietary font files, or sample copy into Theme assets.
- **Contract honesty:** Render only real facts, prices, availability, and actions supplied by `@now-store/theme-contract`. Never invent wishlists, coupon boxes (unless host-provided), predictive search, shipping-progress bars, or unbacked product recommendations.
```
