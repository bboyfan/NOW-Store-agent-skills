---
name: now-theme-create
description: Help NOW Store merchants write a brand DESIGN.md, interpret visual references, design or revise a storefront Theme, or prepare a custom Theme ZIP. 適用於品牌風格、商店主題設計、參考網站分析與主題打包。For a usability review of an existing page, use now-ui-polish.
---

# NOW Theme Create

Respond in the merchant's language. Start with the shopping decision the design should help, such as comparing sizes, seeing materials or choosing a gift. Explain visual choices in everyday terms. Include implementation details only when useful to the person doing the work.

## Choose the deliverable

| Request | Deliver | Stop before |
| --- | --- | --- |
| Reference analysis | Explain the hierarchy, proportions and interactions worth adapting | Changing files or copying assets |
| Brand direction | A concise, reusable `DESIGN.md` in the merchant's language | Writing code unless requested |
| Existing Theme change | The requested changes, preserving approved choices elsewhere | Unrelated redesign |
| Custom Theme package | Source, checks performed, and a ZIP when the necessary tools and files are available | Upload or activation without specific authorization |

If you only have a brief, public URL or image, start there. If you cannot open a link, say so. A static image can support observations about composition, but cannot establish keyboard behavior, exact CSS or checkout success. Ask only for missing information that changes the recommendation. Never request credentials or customer data.

## Develop the design

1. Identify the audience, catalog size, common product options, available photography and primary shopping task. Reuse the merchant's existing brief and approved design decisions.
2. For references, distinguish measurements from estimates. Describe relative proportions, alignment, density and mobile reading order. Explain what to adapt for this catalog. Use licensed fonts and merchant-authorized assets. Do not copy another brand's identity or invent reviews, scarcity, photos or product facts.
3. Explain how the design helps shoppers. For example, a ceramics shop can show the entire vessel, keep capacity beside price and move care details below the purchase controls. Confirm any material change of direction before replacing an approved design.
4. Separate settings a merchant can edit, such as declared colors and fonts, from Theme choices such as image framing, spacing and component layout. Preserve contrast and hierarchy when content or settings change.

## Write a useful DESIGN.md

Use the [public template](https://github.com/bboyfan/NOW-Store-agent-skills/blob/main/design-templates/TEMPLATE.md) if available. The [examples](https://github.com/bboyfan/NOW-Store-agent-skills/tree/main/design-templates) illustrate different directions. If the template is unavailable, write a standalone brief covering:

- Brand, audience, shopping priorities and the visual signature to retain.
- Editable colors and type choices, plus fixed layout and image rules.
- How product cards, prices, options, forms and feedback should work.
- What shoppers see first on the listing, product page and cart, including mobile changes.
- How long names, mixed Traditional Chinese and Latin text, missing images and empty states behave.
- Limits, decisions still needed and what the merchant should verify in preview.

Write rules that help a future designer decide between plausible alternatives. Avoid filler and arbitrary length targets. A design brief alone cannot be uploaded as a working Theme.

## Build or revise a Theme only when requested

Read the [Theme and ZIP checklist](references/theme-contract.md). Inspect the supplied Theme source and compatible contract types. If those are unavailable, provide the design and a precise handoff explaining what is missing. Never invent APIs, claim to have compiled an untested project or rename a text file to ZIP.

- For a new Theme, complete all required surfaces. For a bounded revision, change only the requested presentation and preserve existing settings and working shopping paths.
- Preserve the host's prices, discounts, stock, actions and destinations. Keep Checkout and payment handling with NOW. Use the page editor for page content and local overrides. Do not promise controls the current Theme does not expose.
- Check the intended preview and Theme version. Verify affected mobile and desktop layouts with realistic product names, sparse photos, sold-out options and empty states. Include focus, error and pending states when an action changes.
- Distinguish files created, archive checks, rendered previews and platform review. Describe limitations plainly and give the next actionable step.

An upload request does not authorize switching the live Theme or listing it publicly. Before any store change, confirm the intended store, version and authorized action using the merchant's connected tools. Keep private upload links and credentials out of messages and files.
