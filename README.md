# Gemini & Antigravity Skills (`weijen6`)

本倉庫收錄 **得翼科技有限公司（`weijen6`）** 開發的 Gemini 自訂技能與 Antigravity IDE 輔助規範。

## 目錄結構

- `GEMINI.md`（`v1.0.0`）— Antigravity IDE 全域開發記憶與程式品質規範（涵蓋語言習慣、六大程式原則與網頁 SEO / WCAG 2.2 AA 標準）。
- `gemini/agspec/SKILL.md`（`v1.3.1`）— 產出專為 Antigravity IDE 執行的可下載 `.md` 規格書（支援 `-all`、`-done` 水線、`+1` ~ `+5`、`-from`、`-update`）。
- `gemini/handover/SKILL.md`（`v1.1.0`）— 專案雙檔分離交接（`rules.md` + `project_handover.md`）與煞車接手審查。

---

## 全域規則安裝與更新（`GEMINI.md`）

適用於 **Antigravity IDE**，設定後開啟任何專案皆會自動載入，無需重複交代背景與規範。

### 1. Windows PowerShell 一鍵安裝 / 更新（推薦）
開啟 PowerShell 執行以下指令，會自動建立資料夾並下載最新版本（含防快取機制）：

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.gemini" | Out-Null
irm "[https://raw.githubusercontent.com/weijen6/gemini-skills/main/GEMINI.md?t=$(Get-Date](https://raw.githubusercontent.com/weijen6/gemini-skills/main/GEMINI.md?t=$(Get-Date) -UFormat %s)" -OutFile "$env:USERPROFILE\.gemini\GEMINI.md"
```

## 朋友安裝與更新方式

1. 開啟對應的 `SKILL.md` 點擊右上角 **Raw** 複製全文。
2. 在自己的 Gemini 對話中輸入：「幫我用以下內容建立一個新技能」並貼上全文即可。
3. 日後若有新版釋出，只要在 Gemini 對話輸入 `agspec -update` 或 `handover -update` 即可自動比對版本號並更新。
