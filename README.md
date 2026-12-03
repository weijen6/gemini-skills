# Gemini & Antigravity Skills (`weijen6`)

本倉庫收錄 **得翼科技有限公司 (`weijen6`)** 開發的 Gemini 自訂技能與 Antigravity IDE 輔助規範。

## 目錄結構

- `gemini/agspec/SKILL.md` (`v1.3.1`) — 產出專為 Antigravity IDE 執行的可下載 `.md` 規格書（支援 `-all`、`-done` 水線、`+1`~`+5`、`-from`、`-update`）。
- `gemini/handover/SKILL.md` (`v1.1.0`) — 專案雙檔分離交接（`rules.md` + `project_handover.md`）與煞車接手審查。

## 朋友安裝與更新方式

1. 開啟對應的 `SKILL.md` 點擊右上角 **Raw** 複製全文。
2. 在自己的 Gemini 對話中輸入：「幫我用以下內容建立一個新技能」並貼上全文即可。
3. 日後若有新版釋出，只要在 Gemini 對話輸入 `agspec -update` 或 `handover -update` 即可自動比對版本號並更新。
