---
name: now-theme-create
description: Design, build, and package custom NOW Storefront Themes and reusable DESIGN.md specifications. Use when creating a new brand DESIGN.md, analyzing a visual reference, building a custom 19-surface NOW Store Theme package (.zip), or refining an existing Theme's art direction.
---

# NOW Theme Create

Build distinctive, production-grade NOW Storefront Themes grounded in a clear `DESIGN.md` specification and compliant with the NOW Storefront Theme contract.

## Choose Your Mode

| Request | Output |
| --- | --- |
| Brand design brief | A tailored `DESIGN.md` written from `design-templates/TEMPLATE.md` |
| Visual reference analysis | Structured visual & proportional notes (no coding edits yet) |
| Custom Theme build | Complete 19-surface Theme package + validated `.zip` ready for NOW Store upload |
| Theme evolution / refinement | Scoped updates aligned to the Theme's `DESIGN.md` |

## Step 1: Establish Visual Intent & Write `DESIGN.md`

Before writing Theme code, anchor the design in a `DESIGN.md` document (~100–220 lines) so visual choices stay consistent across all 19 surfaces.

1. **Start from the canonical template and archetype examples:**
   - Blank template: `../../design-templates/TEMPLATE.md`
   - Contrasting archetypes:
     - `../../design-templates/folio.DESIGN.md` — Calm paper catalogue (`0px` corners, warm paper fields, serif + small tracked captions)
     - `../../design-templates/north.DESIGN.md` — Modular hardware system (`#f2f2f2` field, floating glass capsules, monospace + dot-matrix signals)
     - `../../design-templates/minimal.DESIGN.md` — Photography-first lookbook (`32px` rounded media panels, compact `12px–14px` type, pure black pill CTAs)
2. **Clarify missing brand context concisely (3–5 questions max when starting from scratch):**
   - Product category and price posture (e.g., craft stationery, apparel lookbook, hardware, specialty food).
   - Desired visual mood and density (`compact`, `balanced`, or `airy`), plus primary color/font preference.
   - Any reference websites or screenshots to study.
3. **Measure references proportionally—never guess or clone assets:**
   - When studying a live reference site or screenshot, inspect computed CSS where available and explicitly separate visually estimated values from measured CSS values (`role`, `value`, `source`, `scope`, `confidence` in private study notes).
   - Express layout in proportions and relative ratios (e.g., `1.35fr : 0.85fr` PDP split, `5 → 4 → 3 → 2` responsive grid columns) rather than brittle fixed coordinates.
   - Never copy external brand logos, proprietary font files, or photography. Map reference typefaces to NOW's supported open font catalog (`inter`, `noto-sans-tc`, `noto-serif-tc`, `outfit`, `system-sans`, `system-serif`).
   - When converging a built surface against a reference, check in fixed order:
     **largest display size & weight → line height & tracking (never copy negative Latin tracking onto Traditional Chinese) → text contrast levels → hairlines & radii → spacing → states & motion timing.**
4. **Separate Design Set tokens from Theme invariants:**
   - Expose merchant-customizable color roles via `--ds-color-<roleId>` (`design_set_defaults`) in `DESIGN.md` and `editor.ts`.
   - Keep layout ratios, radii, borders, elevation caps, and typographic rules as Theme-owned invariants that survive merchant color or font changes.

## Step 2: Build Within NOW Storefront Boundaries

Read [references/theme-contract.md](references/theme-contract.md) for the exact technical specification.

1. **Satisfy all 19 required surfaces:**
   Export `manifest` and every surface in `REQUIRED_THEME_SURFACES` from `src/index.ts`. Finish empty, loading, error, guest, review, and mobile states with the same visual care as the catalog and PDP.
2. **Scope styles and respect Page Builder cascade layers:**
   - Scope all CSS under `.storefront-theme-root[data-theme-package="<id>"]`.
   - Wrap baseline rules reaching authored Page Builder content inside `@layer now-theme` (`now-theme → now-resource → now-managed → now-advanced`) without `!important`.
   - Style injected Page Builder commerce roots (`.now-add-to-cart-btn`, `.now-product-price`, `.now-product-gallery`, `.now-variant-selector`, `.now-quantity-selector`, `.now-product-availability`) consistently inside `@layer now-theme`.
3. **Use contract primitives and obey hard presentation rules:**
   - Use `MediaImage`, `useOverlayInteraction`, and `AddressFieldProvider`/`AddressInput`/`AddressFieldError` from `@now-store/theme-contract`.
   - **Never nest viewport-fixed Mini Cart or mobile drawers inside an ancestor with `backdrop-filter`, `filter`, `transform`, or `perspective`.** Keep blur/transforms on an inner chrome wrapper; keep drawers and scrims as siblings (or portal to `document.body`).
   - **Constrain blog article media:** `img`, `video`, `iframe`, `figure`, and `table` inside `BlogPost` must stay within `max-width: 100%` inside a `min-width: 0` reading column.
   - **Real buttons for collapsible triggers:** Never use `<span>` or hover-only triggers for expandable menus/drawers, and do not use `role="menu"` / `role="menuitem"` for site navigation. Support `Escape` close + focus return and ensure closed overlays never widen `documentElement.scrollWidth`.
   - **Traditional Chinese & long-text resilience:** Test long Traditional Chinese titles, mixed Latin/CJK strings, long variant labels, and `min-width: 0` grid tracks. Never fix overflow by shrinking body text below readable sizes.
   - **Honest content only:** Render only real facts and actions provided by `@now-store/theme-contract`. Never invent wishlists, coupon inputs, predictive search, shipping-progress bars, or unbacked product recommendations.

## Step 3: Package & Submit `.zip`

1. Place `package.json` (valid JSON with `name` and `version`) at the **root** of the `.zip` archive (not nested inside an extra parent folder).
2. Remove `node_modules/`, `.git/`, local test caches, and any executable/binary extensions (`.node`, `.so`, `.dylib`, `.dll`, `.exe`, `.sh`, `.bat`, `.cmd`, `.ps1`, `.wasm`, `.jar`).
3. Keep archive sizes within host limits: `<= 24 MiB` compressed `.zip`, `<= 2,000` files, `<= 8 MiB` single uncompressed file, `<= 64 MiB` total uncompressed.
4. Upload through **NOW Store Console → Theme / 主題** (requires Growth plan or above) or via **NOW Store MCP** (`themes.uploads.prepare` → upload `.zip` → `themes.uploads.finalize`, checking review status with `themes.submissions`). Platform review and release compilation must complete before the Theme can be installed or activated.
