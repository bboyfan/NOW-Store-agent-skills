# NOW Store Agent Skills

用 AI 規劃商店風格、改善手機購物體驗，或準備自訂主題。你可以先取得建議，再決定要修改哪些地方。

[English](#english) · [NOW Store 說明中心](https://help.nowstore.app/ai/agent-skills/)

## 選擇你要做的事

| 我想要… | 交給 AI 的資料 | 使用的 Skill | 可以拿到什麼 |
| --- | --- | --- | --- |
| 決定品牌風格 | 商品類型、客群、喜歡的風格 | [主題設計](skills/now-theme-create/SKILL.md) | 一份可交給設計師或 AI 使用的 `DESIGN.md` |
| 參考別家商店的設計 | 參考網址或你提供的畫面 | [主題設計](skills/now-theme-create/SKILL.md) | 適合自己品牌的排版與互動建議 |
| 找出手機購物卡住的地方 | 公開商品頁網址、畫面或問題描述 | [前台優化](skills/now-ui-polish/SKILL.md) | 依影響排序的問題、調整方式與複查步驟 |
| 改善已製作的頁面 | 頁面預覽和想改善的區塊 | [前台優化](skills/now-ui-polish/SKILL.md) | 區分主題設定、頁面編輯器和需要改程式的項目 |
| 製作可送審的主題 | 已確認的設計方向、可編輯的主題專案與相容的開發工具 | [主題設計](skills/now-theme-create/SKILL.md) | 主題原始碼、檢查結果與送審用 ZIP |

## 開始使用

**用 AI 對話工具**　先貼上這段，再從下方挑一個任務。

```text
請讀取 https://github.com/bboyfan/NOW-Store-agent-skills 中與我的任務相關的 SKILL.md，
用繁體中文回答。如果你無法讀取連結，請告訴我要附上哪些檔案。
```

若工具無法讀取連結，請從上表下載對應的 `SKILL.md`，並附上任務需要的範本或參考文件。無法開啟店面時，可以提供已遮蔽個資的畫面。請勿提供密碼、驗證碼、金鑰、顧客資料或私人訂單連結。

**用支援 Skills 的工具**　在你的專案目錄執行下列指令，依提示選擇工具和技能。手動安裝時請複製完整的技能資料夾，保留 `references/`。

```sh
npx skills add bboyfan/NOW-Store-agent-skills
```

這兩個技能提供操作指引，未附可直接安裝的主題或完整開發套件。AI 仍需具備相應的工具與授權才能讀取商店、編輯檔案或操作後台。你可以要求只做分析。若要修改，先在草稿或預覽確認，另行決定是否送審或啟用。

## 可直接複製的提示詞

### 幫品牌定風格

```text
請使用 now-theme-create。我經營手作茶器店，顧客常用手機比較容量、釉色與價格。
希望照片保留完整器形，整體安靜、有留白，但不要讓規格難找。
先說明你建議的商品列表與商品頁安排，再整理成繁體中文 DESIGN.md。
只問會影響設計的缺漏資訊。先不要寫程式或修改商店。
```

### 檢查手機購物流程

```text
請使用 now-ui-polish，檢查這個商品頁：[貼上公開網址或附上畫面]。
從選規格、加入購物車到查看合計，列出最影響購買的問題。
每項說明在哪裡發生、我能在哪裡調整、怎麼確認已改善。
分開列出已看到的現象和需要實機確認的部分。只做檢查，不送出訂單。
```

### 改善已完成的銷售頁

```text
請使用 now-ui-polish。我想保留現有品牌字體與配色，只調整附圖中的商品區塊。
手機上長品名擠到價格，選項也很難點。請先給我可以在頁面編輯器嘗試的步驟。
如果需要修改主題程式，請另外列出給設計師的說明。不要改動其他頁面。
```

### 製作自訂主題

```text
請使用 now-theme-create，依據我提供的 DESIGN.md 和主題專案製作自訂主題。
先確認有哪些檔案和工具，再檢查完整性、手機與桌面預覽、長品名、缺圖及空購物車。
能打包時請交付 ZIP，列出已驗證項目與仍待確認的地方。不要直接上傳或啟用。
```

## 設計範本

從 [空白範本](design-templates/TEMPLATE.md) 開始，或選接近品牌的範例。範本記錄設計決策，無法直接當作主題 ZIP 上傳。

| 範例 | 適合的需求 | 可以參考的設計 |
| --- | --- | --- |
| [Folio](design-templates/folio.DESIGN.md) | 文具、插畫、生活選品 | 紙感底色、深綠按鈕、襯線標題 |
| [North](design-templates/north.DESIGN.md) | 器材、配件、多規格商品 | 模組化分區、等寬標籤、清楚的規格層次 |
| [Minimal](design-templates/minimal.DESIGN.md) | 服飾、攝影、形象型商品 | 大幅照片、留白、簡潔的購買按鈕 |

## 主題上傳與啟用

只有製作自訂主題時才需要 ZIP。先在 NOW Store 後台的主題管理確認方案及帳號權限。準備送審時，請參考 [主題規格與 ZIP 檢查](skills/now-theme-create/references/theme-contract.md)。上傳後請查看送審狀態，通過審核與建置後再預覽、安裝及啟用。若線上畫面沒有更新，先確認目前啟用的主題和版本。

## English

Use [now-theme-create](skills/now-theme-create/SKILL.md) for a brand brief, reference study, custom Theme build or scoped redesign. Use [now-ui-polish](skills/now-ui-polish/SKILL.md) for a storefront or Page Builder review and targeted improvements.

Install with `npx skills add bboyfan/NOW-Store-agent-skills`, or attach the relevant skill and its references to your AI conversation. Start with a public product URL, a redacted image or the [design template](design-templates/TEMPLATE.md). Keep passwords, customer details and private links out of chat.

Try this prompt:

> Use now-ui-polish to review my mobile product page. Check whether a shopper can compare variants, see the price and reach the cart. Separate verified issues from recommendations, and tell me what I can change in the editor. Do not change the live store or place an order.

A design brief describes the intended result. Building a Theme ZIP requires compatible project files and tools. See the [package checklist](skills/now-theme-create/references/theme-contract.md). Installation of these skills grants no store access. Upload, review, installation and live activation are separate steps.

## License

[MIT](LICENSE)
