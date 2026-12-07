# NOW Storefront Theme Contract Reference

Public technical reference for building and packaging custom NOW Storefront Themes.

## 1. Required Surfaces (`REQUIRED_THEME_SURFACES`)

A Theme package's `src/manifest.ts` must declare `REQUIRED_THEME_SURFACES` via `defineThemeManifest`, and `src/index.ts` must export `manifest` plus every one of the 19 surfaces below:

1. `Header` (also owns the store announcement bar)
2. `Footer`
3. `ProductCard`
4. `ProductDetail`
5. `ProductListing`
6. `BlogIndex`
7. `BlogPost`
8. `Cart`
9. `AccountAuth`
10. `AccountSecurity`
11. `MemberShell`
12. `MemberOverview`
13. `MemberProfile`
14. `MemberAddresses`
15. `OrderList`
16. `OrderDetail`
17. `GuestOrderLookup`
18. `GuestOrderStatus`
19. `ReviewSubmission`

## 2. Package Structure & Dependencies

- Keep runtime dependencies strictly minimal: `@now-store/theme-contract` as the contract dependency, with `react` / `react-dom` declared as peer dependencies.
- Expose `./src/index.ts` as `main`/`types` and export `./manifest`.
- Never import Node-only subpaths or Node built-ins (`node:fs`, `node:crypto`, `node:path`) from any browser entrypoint reachable from `src/index.ts`.
- Never hardcode internal API calls, direct persistence, or duplicated commerce DTOs; render only typed facts, callbacks, and host-resolved URLs passed by the contract.

## 3. Supported Font Catalog IDs

Map visual direction font choices to NOW's built-in font catalog IDs (`DesignSetV3.typography.headingFontId` / `bodyFontId`) instead of bundling or linking commercial font files:

| Font ID | Display Name | Category |
| --- | --- | --- |
| `inter` | Inter | Sans-serif |
| `noto-sans-tc` | Noto Sans TC (思源黑體) | Sans-serif |
| `noto-serif-tc` | Noto Serif TC (思源宋體) | Serif |
| `outfit` | Outfit | Sans-serif |
| `system-sans` | System Sans-Serif | Sans-serif |
| `system-serif` | System Serif | Serif |

## 4. Design Tokens & Cascade Layers

- **Merchant-editable Design Set variables:** `--ds-color-<roleId>` (declared in your Theme's `editor.ts` groups and mapped in `manifest.campaignColorRoles` and `manifest.hostColorRoles`).
- **Host semantic projection (`--now-color-*`):** `primary`, `on-primary`, `accent`, `on-accent`, `background`, `surface`, `text`, `muted`, and `border`. Map every host role to a real role declared in `editor.ts`.
- **Theme-private tokens:** Radius, max-width, gutters, shadows, status feedback colors (`error`, `ok`), and derived surface tints stay Theme-owned CSS custom properties scoped under `.storefront-theme-root[data-theme-package="<id>"]`.
- **Page Builder cascade order:** `now-theme` → `now-resource` → `now-managed` → `now-advanced`.
  - Wrap base rules that reach authored Page Builder content inside `@layer now-theme` and never use `!important` on authorable properties.
  - Style Page Builder commerce controls beneath `.storefront-theme-root[data-theme-package="<id>"] .now-page-artifact-root`:
    `.now-add-to-cart-btn`, `.now-product-price`, `.now-product-gallery`, `.now-variant-selector`, `.now-quantity-selector`, `.now-product-availability`.

## 5. Contract Primitives

- **`@now-store/theme-contract/media-image`:** Use `MediaImage` with explicit `imageRole` (`thumbnail`, `logo`, `card`, `content`, `product`, `hero`) and accurate `sizes` hints. Set `priority` only on the primary above-the-fold image.
- **`@now-store/theme-contract/overlay`:** Use `useOverlayInteraction` for focus entry/return, `Escape` dismissal, modal isolation, and scroll lock while keeping full Theme ownership of drawer/popover markup and animation.
- **`@now-store/theme-contract/address-fields`:** Use `AddressFieldProvider`, `AddressInput`, and `AddressFieldError` to preserve canonical field names, autofill semantics, and server validation bindings.

## 6. Archive & Submission Limits (`.zip`)

| Rule | Limit / Requirement |
| --- | --- |
| Root manifest | `package.json` at the `.zip` root with valid JSON, `name`, and `version` |
| Upload ZIP size | Max `24 MiB` |
| File count | Max `2,000` archive entries |
| Single file size | Max `8 MiB` uncompressed |
| Total extracted size | Max `64 MiB` uncompressed |
| Compression methods | Standard Store (`0`) or Deflate (`8`) only |
| Forbidden payloads | No `node_modules/`, `.git/`, or executables (`.node`, `.so`, `.dylib`, `.dll`, `.exe`, `.sh`, `.bat`, `.cmd`, `.ps1`, `.wasm`, `.jar`) |
| Submission channels | NOW Store Console (**Theme / 主題**, Growth plan+) or NOW Store MCP (`themes.uploads.prepare` → upload → `themes.uploads.finalize`, status via `themes.submissions`) |
