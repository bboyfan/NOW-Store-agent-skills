# NOW Storefront Theme Contract Reference

給製作自訂主題的商家與設計師。若只想調整店面風格，先確認主題設定和頁面編輯器能否完成。只有製作或檢查主題套件時才需要以下規格。

Use this checklist with a compatible NOW Theme project and its contract types. A visual brief, a static website or a ZIP of this skills repository cannot serve as a Theme. Only report checks actually performed. Platform validation and review are separate.

## 1. Required Surfaces (`REQUIRED_THEME_SURFACES`)

Use `defineThemeManifest` with `requiredSurfaces: REQUIRED_THEME_SURFACES`. Export the manifest as `manifest`, a valid `ThemeEditorDefinitionV1` value and the following named components from `src/index.ts`. Include the real empty, pending, unavailable and error states where applicable.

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

A Mini Cart, Quick Add, hover image swap, sticky purchase dock and gallery gestures are optional. Preserve a working product link and cart destination without shortcuts. The platform controls Checkout, payment and Campaign flows. Do not recreate them inside a Theme.

## 2. Package identity and files

- Use one unique package ID such as `tea-studio`. Use 1–64 lowercase letters, digits or hyphens, starting with a letter or digit. Match `package.json` name, `manifest.id` and the default Design Set's `themePackageId`. Use the same version in the package and manifest. Keep the ID stable for updates. Do not reuse an example Theme's identity.
- Put `package.json` at the ZIP root. Set `main` and `types` to `./src/index.ts`. Expose the main entry and `./manifest`. Include `src/styles.css` and every source file the Theme imports. A typical project also has `src/manifest.ts` and `src/editor.ts`.
- Use `@now-store/theme-contract` as the only runtime dependency. Declare React as a peer and React DOM as a peer if needed. Allowed development dependencies are `typescript`, `@types/react` and `@types/react-dom`. No optional dependencies. Use compatible versions from the supplied project.
- Keep browser code free of Node-only modules, custom API calls, private credentials and tracking scripts. Render the typed data and actions NOW provides. Preserve links including their query strings. Never calculate a second set of totals or derive payment success from the appearance of a page.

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

The design template groups nine roles under `host_color_roles` for planning. Translate those roles into two manifest fields. Use `campaignColorRoles` for `primary`, `accent`, `surface`, `text`, `muted` and `border`. Use `hostColorRoles` for `background`, `onPrimary` and `onAccent`. Each value must name an existing editor color role with a matching default. The template's `scale` examples are design notes. Follow the actual typography type for the complete set of values.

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

## 6. Shopping and editor checks

- Show the full product in primary photos by default. Keep a single photo visible even when supplied as the alternate. For optional decorative hover images, use `hoverPreview` and wait for `[data-hover-ready]` before hiding the primary. Check a failed image load and touch-only browsing.
- Preserve the host's variant eligibility and purchase feedback. If a shopper needs to choose options, offer a route to do so. Repeated taps while the action is pending must not submit twice.
- Use real buttons for disclosures and links for destinations. Check keyboard access, Escape and focus return. Keep fixed drawers outside transformed or filtered containers. Closed panels must not trap focus or widen the page.
- Keep article images, videos, embeds and tables within the reading column. Verify long Traditional Chinese titles and mixed-script labels on narrow screens.
- Verify editor changes affect the intended region and survive preview. Preserve saved field IDs, types and option values on updates. Test a merchant color change and a page-specific override. Theme defaults should yield to those settings.

## 7. Archive & Submission Limits (`.zip`)

| Rule | Limit / Requirement |
| --- | --- |
| Root manifest | `package.json` at the `.zip` root with valid JSON, `name`, and `version`. No nested `package.json` |
| Upload ZIP size | Max `24 MiB` |
| File count | Max `2,000` archive entries |
| Single file size | Max `8 MiB` uncompressed |
| Total extracted size | Max `64 MiB` uncompressed |
| Maximum compression ratio | 100:1 per file |
| Compression methods | Standard Store (`0`) or Deflate (`8`) only |
| Forbidden payloads | No `node_modules/`, `.git/`, or executables (`.node`, `.so`, `.dylib`, `.dll`, `.exe`, `.sh`, `.bat`, `.cmd`, `.ps1`, `.wasm`, `.jar`) |

Inspect the actual archive listing before handing it over. Use relative paths with forward slashes and unique entries. Exclude parent path segments, symlinks, caches, secrets, customer exports, unrelated files and build output. Avoid a wrapper folder around the project.

## 8. Submission and troubleshooting

1. Confirm the intended store, plan and Theme permissions in NOW Store Console. If upload is unavailable, check access with the store owner. Never ask for their password.
2. With authorization, submit the ZIP from the Theme area. If using an authorized NOW Store connection instead, check the available actions and their current inputs. Use `themes.uploads.prepare`, send the file only to the returned upload target as instructed, then use `themes.uploads.finalize`. Do not expose upload URLs or headers.
3. Check the submission in Console or through `themes.submissions` or `themes.submissions.detail`. After an interruption, verify its status before starting another upload. Do not repeat an uncertain write with a fresh key.
4. For a rejected archive, inspect the reported file, ZIP root, dependencies, package ID, exports and editor definition. For a pending review, report that status. A successful upload alone does not establish approval or availability.
5. After approval and build, verify the intended version and preview it before live activation. Installation, activation and public listing require their own authorization. If the live page still shows the old design, compare the active version with the one reviewed.
