# Storefront checks for designers and editors

Pick the relevant section. Use preview data or an authorized test cart for interactions. Keep real customer details out of examples and reports.

## Content and layout

- Compare a narrow phone, a desktop and the actual width of a constrained page block when relevant. Check the content width inside the block as well as the viewport. Let a deliberate carousel or table scroll within its own region.
- Try a title such as `手工釉陶咖啡杯組｜霧灰白 Limited Edition 350 mL`, a long option name and a price with thousands separators. Check normal, sale and sold-out cards side by side. Keep price, unit and currency legible together.
- For editable code, allow flexible columns to shrink with `min-width: 0`. Wrap long identifiers locally. Keep intentional numeric alignment with tabular figures when useful. Avoid negative Latin tracking on Traditional Chinese text. Do not hide overflow across the page or truncate essential information.
- Show the entire product in primary photos. Try a portrait, a landscape, one image and no image. If hover swaps are offered, the primary must stay visible while the alternate loads or fails. Verify that a touch-only shopper can still open the product.
- For Page Builder, compare the block in preview and on the intended version. A local override should still work after a shared style changes. Check a plain product and a configurable one in the same space.

## Shopping actions and states

- Check the product link separately from Quick Add. When multiple options require a choice, keep a clear path to selection. During a pending add, repeated taps must not create an unintended duplicate.
- Distinguish impossible combinations from valid sold-out variants. Make the selection reversible. Show feedback beside the action currently in view, including a sticky mobile control.
- Check the difference between loading, no matches, empty, unavailable, declined and failed states. Preserve discounts, gifts, quantities and the order of monetary information. A failed order lookup cannot establish that the shopper has no orders.
- Provide visible form labels, useful examples and field-specific feedback where supplied. Explain unmet prerequisites next to disabled controls. Allow paste and autofill. Check that confirming a Traditional Chinese IME candidate with Enter does not submit a form.
- If a checkout or payment issue appears, record the step, device and redacted message. Do not place orders or repeat uncertain transactions to test the design.

## Accessibility, overlays and motion

- Check real foreground and background combinations, including hover, focus, disabled and photo overlays. Aim for at least 4.5:1 for normal text. Report a measured value only when both colors and the effective background are known.
- Use meaningful heading order, native links for navigation and buttons for actions. Keep visible focus, logical tab order and descriptive control names. Hide decorative icons from assistive technology. Expose disclosure state with `aria-expanded` and associate the controlled region when applicable.
- Verify Escape, focus return and access to the background according to the interaction. Trap focus only for modal dialogs. On close or resize, release any scroll lock and remove hidden controls from the tab order. Keep viewport-fixed drawers outside blurred, filtered or transformed ancestors.
- Check comfortable tapping, pinch zoom, text enlargement, the on-screen keyboard and bottom safe areas. A 16px mobile input is a useful starting point. Never disable zoom to compensate for layout.
- Respect reduced motion. Prefer explicit transition properties, short effects and native scrolling. Avoid continuous blur, unbounded animation loops and alternating layout reads and writes. Compare actual measurements under equivalent conditions before claiming a speed improvement.
