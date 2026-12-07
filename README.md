# NOW Store Agent Skills

Official public Skills and `DESIGN.md` templates for designing, building, and polishing **NOW Store** storefronts and custom Themes with AI coding agents (Claude Code, Codex, Cursor, and AI chat apps).

[繁體中文說明](#繁體中文說明) · [NOW Store Help Center (中文說明中心)](https://help.nowstore.app/ai/agent-skills/)

---

## Install

### Using Skills CLI (Claude Code / Codex / Cursor)

```bash
npx skills add bboyfan/NOW-Store-agent-skills
```

### Manual / AI Chat Apps

Copy any file from `design-templates/` or `skills/` into your project or paste this repository URL directly into your AI conversation.

---

## Repository Contents

### Skills (`skills/`)

| Skill | Purpose | Key Files |
| --- | --- | --- |
| [`now-theme-create`](skills/now-theme-create/SKILL.md) | Create a tailored `DESIGN.md`, analyze visual references proportionally, build a 19-surface NOW Storefront Theme, and package a valid `.zip` for upload. | [`SKILL.md`](skills/now-theme-create/SKILL.md)<br>[`references/theme-contract.md`](skills/now-theme-create/references/theme-contract.md) |
| [`now-ui-polish`](skills/now-ui-polish/SKILL.md) | Audit and polish storefront Themes and Page Builder pages across hierarchy, Traditional Chinese typography, accessibility, mobile touch, and motion performance. | [`SKILL.md`](skills/now-ui-polish/SKILL.md) |

### Design Templates (`design-templates/`)

| File | Archetype | Style Summary |
| --- | --- | --- |
| [`TEMPLATE.md`](design-templates/TEMPLATE.md) | Blank Starter | Canonical YAML + 6-section `DESIGN.md` separating merchant-editable Design Set defaults (`--ds-color-*`) from Theme invariants. |
| [`folio.DESIGN.md`](design-templates/folio.DESIGN.md) | Calm Paper Catalogue | White catalogue floor, warm paper secondary fields, deep green actions, `Noto Serif TC` titles, `0px` corners. |
| [`north.DESIGN.md`](design-templates/north.DESIGN.md) | Modular Hardware System | Cool grey `#f2f2f2` field, floating blurred capsules, white surface panels, monospace labels, dot-matrix signals, `#050505` footer. |
| [`minimal.DESIGN.md`](design-templates/minimal.DESIGN.md) | Photography-First Lookbook | Near-white canvas, `32px`-rounded `4:5` media panels, quiet `12px–14px` typography, pure black pill CTAs. |

---

## Quick Prompt Examples

### 1. Create a brand `DESIGN.md`

```text
Read `design-templates/TEMPLATE.md` and the three example files (`folio.DESIGN.md`, `north.DESIGN.md`, `minimal.DESIGN.md`) in `bboyfan/NOW-Store-agent-skills`. Ask me 3–5 focused questions about my brand, product catalog, and visual references, then generate a custom `DESIGN.md` that uses NOW's `--ds-color-*` Design Set roles and Traditional Chinese typography rules. Do not copy external logos, photos, or commercial fonts.
```

### 2. Build a custom NOW Store Theme (`.zip`)

```text
Follow `skills/now-theme-create/SKILL.md` and `skills/now-theme-create/references/theme-contract.md` using our confirmed `DESIGN.md`. Build a complete 19-surface NOW Storefront Theme scoped under `@layer now-theme`, verify desktop and mobile edge cases (long Traditional Chinese names, empty states, single images), and package a `.zip` with `package.json` at the root ready for upload in NOW Store Console.
```

### 3. Polish storefront UI

```text
Follow `skills/now-ui-polish/SKILL.md` to inspect our storefront theme or page on both desktop and mobile viewports. Fix confirmed hierarchy, Traditional Chinese wrapping, contrast, accessibility, and motion performance issues while preserving our `DESIGN.md` direction.
```

---

## 繁體中文說明

本公開儲存庫收錄 **NOW Store** 官方前端設計 Agent Skills 與 `DESIGN.md` 設計系統範本，給商家、設計師與外部開發者搭配 AI 工具（Claude Code、Codex、Cursor 或支援連結的 AI 對話 App）使用。

### 包含內容

- **`skills/now-theme-create`**：引導 AI 先幫品牌定好 `DESIGN.md` 視覺規範、按 NOW Storefront Theme 合約實作完整 19 個商店頁面（Surface），並正確打包可上傳至商店後台的 `.zip` 主題檔。
- **`skills/now-ui-polish`**：檢查並優化商店前台的資訊層級、繁體中文混排斷行、無障礙操作、手機版觸控體驗與動畫效能，同時不破壞原本的 `DESIGN.md` 風格方向。
- **`design-templates/`**：提供空白標準範本（[`TEMPLATE.md`](design-templates/TEMPLATE.md)）與 3 套風格反差極大的實戰範本：
  - [`folio.DESIGN.md`](design-templates/folio.DESIGN.md)：紙感插畫目錄（白底暖紙色、深綠按鈕、全直角）
  - [`north.DESIGN.md`](design-templates/north.DESIGN.md)：模組硬體風（淺灰畫布、懸浮玻璃膠囊、等寬字與點陣訊號）
  - [`minimal.DESIGN.md`](design-templates/minimal.DESIGN.md)：留白攝影畫報（`32px` 大圓角圖框、12–14px 靜謐小字、純黑膠囊按鈕）

### 快速開始

1. **安裝 Skills CLI（Claude Code / Codex / Cursor）：**
   ```bash
   npx skills add bboyfan/NOW-Store-agent-skills
   ```
2. **直接使用現成範本或一鍵複製中文提示詞：**
   請前往 [NOW Store 說明中心：使用官方 Agent Skills 與設計範本](https://help.nowstore.app/ai/agent-skills/)，直接複製中文提示詞貼到 AI 對話中使用。
3. **上傳自訂主題須知：**
   在商店後台 **Theme / 主題** 上傳自訂 `.zip` 主題需要 **Growth** 以上方案（如 Grow、PRO、Partner），且送審並通過平台建置審核後才能安裝啟用。

---

## License

[MIT](LICENSE)
