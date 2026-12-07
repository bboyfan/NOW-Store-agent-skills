---
name: now-ui-polish
description: Audit and polish NOW Storefront Themes and Page Builder storefront pages for visual hierarchy, Traditional Chinese typography, accessibility, responsive behavior, and animation performance. Use when fixing storefront UI issues or running a desktop/mobile polish pass.
---

# NOW UI Polish

Turn observed storefront UI issues into clean, owner-level fixes that honor the Theme's `DESIGN.md` direction without inventing decorative noise or breaking contract boundaries.

## 1. Confirmed Defect Standard

Before reporting or fixing a problem, verify all three conditions:
1. **Design, usability, or contract basis:** It conflicts with the Theme's approved `DESIGN.md`, accessibility baseline, or NOW contract behavior.
2. **Observed on rendered surface:** It actually occurs on desktop or mobile viewports (never promote source-only guesses as verified defects; list uninspected candidates separately).
3. **Concrete single fix:** It can be resolved cleanly using existing Design Set tokens (`--ds-color-*`), Theme-private tokens, or semantic HTML/CSS—without inventing a competing token system.

## 2. Priority Order for Fixes

Work top-down rather than chasing micro-pixels first:

1. **Hierarchy & Layout Structure**
   - Group related controls closer than separate sections; align repeated card baselines, form labels, and table columns.
   - Fix structural crowding or competing emphasis before tweaking padding, border radii, or subtle tints.
   - Keep intentional table/scroller overflow contained to its element so the whole page never scrolls horizontally.
2. **Typography & CJK / Mixed-Script Resilience**
   - Test Traditional Chinese alongside Latin product names, SKU IDs, URLs, and currency amounts.
   - Never apply negative Latin `letter-spacing` to Traditional Chinese prose or headings (`>= 0em` for CJK body/headings).
   - Use `font-variant-numeric: tabular-nums` and `white-space: nowrap` for prices, quantities, and counters, paired with `min-width: 0` and `overflow-wrap: anywhere` on titles so long names wrap cleanly without squashing prices.
   - Never solve clipping by shrinking text below legible sizes.
3. **Color, Contrast & States**
   - Check actual rendered foreground/background contrast (including translucent/blurred pills and overlay text over photography), targeting `>= 4.5:1` for normal body text.
   - Preserve distinct states: empty, no search match, loading, pending, disabled, error, and permission-blocked (`unavailable`). Never disguise errors as empty states.
4. **Forms, Copy & Feedback**
   - Keep visible labels outside inputs; placeholders hold examples only.
   - Place action and validation errors directly next to the control or action that failed—never rely solely on an auto-dismissing toast for critical errors.
   - Never block pasting (`onPaste` prevention) in any `input` or `textarea`.
   - When a submit button is disabled due to unmet prerequisites (outside transient pending states), display the reason visibly nearby.
   - Keep Enter-key handlers IME-safe so Traditional Chinese candidate selection (`isComposing`) never submits forms prematurely.
5. **Accessibility & Keyboard / Touch Ergonomics**
   - Use native `<button>`, `<a>`, and `<details>` without stacking redundant ARIA roles; mark purely decorative SVGs/icons `aria-hidden="true"`.
   - Add `aria-expanded` and `aria-controls` on custom non-native disclosure/dropdown/drawer triggers.
   - Never use `tabindex` greater than `0`.
   - Keep heading levels sequential (`h1` → `h2` → `h3`) within the page skeleton without skipping levels.
   - Keep essential actions usable without hover (touch and keyboard paths must reach variant selection, Quick Add, and product info).
   - Use at least `16px` font size on mobile text inputs (`<= 767px`) to prevent automatic iOS Safari zoom without disabling viewport zoom.
6. **Motion & Rendering Performance**
   - Use explicit CSS transition properties (`transition: opacity ..., transform ...`), never `transition: all`.
   - Never interleave DOM layout reads (`offsetHeight`, `getBoundingClientRect`) and style writes inside the same frame; measure once before writing, or animate `transform` and `opacity` directly.
   - Never drive animations from `scroll` events or `scrollY` polling; prefer `IntersectionObserver` or native CSS `animation-timeline` with `prefers-reduced-motion` guards.
   - Every `requestAnimationFrame` loop must have an explicit stop condition.
   - Never animate CSS custom properties (`--*`) for `transform`, `opacity`, or position, or animate inherited custom properties across subtrees.
   - Keep animated `blur` small (`<= 8px`), short, and one-shot only—never continuous or on large surfaces.
   - Honor `@media (prefers-reduced-motion: reduce)` across all entrances, hover zooms, and drawer slides.
   - Verify fixed drawers/Mini Cart sit outside any blurred or transformed ancestor so `position: fixed` stays anchored to the viewport.

## 3. Stress Checks & Reporting

When validating fixes on desktop (`~1440px`) and mobile (`~375px–390px`), exercise realistic edge cases:
- Long Traditional Chinese product and store names, mixed Chinese + English titles, and multi-word variant names.
- Single-image galleries, missing product photography, zero reviews, and empty cart states.
- Scoped Page Builder overrides (`@layer now-theme` must still yield cleanly to authored styles).

Report only directly observed visual and functional outcomes; label any unvisited breakpoints, states, or environments as `NOT RUN`.
