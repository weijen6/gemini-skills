---
name: handover
description: 支援自動安裝至 Antigravity IDE 全域技能目錄，並產生「雙檔分離」架構的專案交接檔（rules.md 靜態基底規格檔 + project_handover.md 動態原始碼檔）：原始碼全部放在 project_handover.md（100% 完整寫出，嚴禁省略），其餘所有內容（引導指令、專案目錄樹、完整開發規格與規則、自動動態適應單機或 Client-Server 架構、環境與介面要求、歷輪與本輪累加之變更明細含打包時間與使用者身份、自我檢查清單）全部放在 rules.md；或在上傳交接檔時執行帶有煞車限制的接手審查。
metadata:
  author: 得翼科技有限公司 (weijen6)
  version: "1.1.1"
  updated: "2026-12-04"
  repo: https://github.com/weijen6/gemini-skills
  raw_url: https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handover/SKILL.md
---

# 專案雙檔交接與防漏接力機制 (Anti-Drift Dual-File Handover Edition)

- **Author:** 得翼科技有限公司 (`weijen6`)
- **Version:** `1.1.1` (`2026-12-04`)
- **GitHub:** `https://github.com/weijen6/gemini-skills`

## 核心鐵律與操作紀律

0.  **初次自動安裝至全域技能目錄（First-Time Global Self-Installation）**：
      - 當使用者貼上本技能的上游網址（`raw_url`）或要求安裝此技能（例如「安裝這個技能」、「install handover」），且本機全域目錄 `~/.gemini/antigravity/skills/handover/SKILL.md` 尚未存在時：
      - **若具備終端機執行權限（Antigravity IDE 環境）：** 立即執行對應作業系統的指令，自動建立全域技能資料夾並以 UTF-8 無 BOM 下載儲存最新版的 `SKILL.md`：
        - **Windows (PowerShell)：**
          ```powershell
          $dir = "$env:USERPROFILE\.gemini\antigravity\skills\handover"
          New-Item -ItemType Directory -Force -Path $dir \vert{} Out-Null$url = "[https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handover/SKILL.md?t=$](https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handover/SKILL.md?t=$)([DateTimeOffset]::UtcNow.ToUnixTimeSeconds())"
          $content = (Invoke-WebRequest -Uri$url -UseBasicParsing).Content
          [System.IO.File]::WriteAllText("$dir\SKILL.md", $content, [System.Text.UTF8Encoding]::new($false))
          ```
        - **macOS / Linux (Bash)：**
          ```bash
          mkdir -p ~/.gemini/antigravity/skills/handover && curl -fsSL "[https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handover/SKILL.md?t=$(date](https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handover/SKILL.md?t=$(date) +%s)" -o ~/.gemini/antigravity/skills/handover/SKILL.md
          ```
      - 確認檔案建立且非空後，回報 `handover` 已成功安裝至全域技能目錄（本輪安裝動作不產出專案交接檔）。
      - **若處於無本機終端機權限的純網頁環境（如網頁版 Gemini）：** 直接顯示上述一鍵安裝指令供使用者貼上本機終端機執行。
1.  **雙檔職責與首行 H1 命名鎖定（Dual-File & H1 Lock）**：
      - **`rules.md`（完整規格、引導與交接書）**：**第一行強制為 `# rules`**（防止下載器自動加上專案名稱前綴導致檔名錯誤）。放置除了原始碼以外的所有內容，嚴禁合併或省略任何區段。
      - **`project_handover.md`（純原始碼與設定檔）**：**第一行強制為 `# project_handover`**。**僅放置「所有完整原始碼與設定檔」**（每個檔案必須 100% 完整寫出，嚴禁使用 `// rest of code omitted` 或 `TODO` 省略）。除此之外，不得夾雜規則長文。
2.  **嚴禁在對話中傾印原始碼與長文**：絕對不能直接把整份規則或原始碼貼在對話氣泡（Chat）中，避免觸及 Token 限制與畫面雜亂。
3.  **雙純文字檔案原則**：匯出時必須分別產生獨立的 `rules.md` 與 `project_handover.md`。嚴禁打包成 `.zip` 檔案，也嚴禁將兩者合併為單一檔案。
4.  **架構動態適應（單機 vs Client-Server）**：
      - 產出交接檔前，必須先判斷當前專案是**單機應用程式（Standalone Desktop / CLI / Script / Web App）還是具備前後端 / Client-Server 架構**。
      - 若為單機專案，`rules.md` 中的第三點改為對應的「核心模組與系統架構詳細規格」，並在第四點明確標註「單機專案，略過 Server 端規格」；若為 Client-Server 專案，則必須完整包含 Client 與 Server 端詳細規格，嚴禁合併。
5.  **環境與介面要求全面記錄（允許動態調整）**：
      - 在 `rules.md` 的 **Client 端**與 **Server 端**（或單機核心模組）詳細規格與邏輯中，必須完整記錄對話中所提到的所有**開發環境**、**使用環境**、**介面要求**等條件細節。
      - **允許隨專案進展彈性調整與刪減**：若因專案需求變更、架構重構或規則推翻而不再需要的舊規格、舊欄位或舊邏輯，可以隨專案進展自由增減、修改或刪除，不必強行保留過時的設計。
6.  **規格隨每輪修改同步演進與增減（Dynamic Refactoring）**：
      - 每當專案有新修改、增減功能或調整邏輯時，`rules.md` 中的**「專案核心目標」**、**「Client/Server 規格」** 以及 **「自我檢查清單 (Self-Check Verification)」** 必須跟著同步修改、增減或重構，確保交接檔記載的是當前最新且正確的狀態。
7.  **歷輪變更明細累加與時人記錄歸位**：
      - `rules.md` 中的「五、 本輪與歷輪累加之對話新增與變更明細」必須**累加**先前檔案中所有的歷史變更明細（`D-1`, `D-2`, `D-3`...），並在下方追加當前對話的新變更。
      - **「打包日期時間 (UTC/Local)」** 與 **「本輪對話使用者名稱/身分」** 必須精準放置於 **`rules.md` 第五點的開頭處**。
8.  **遠端版本更新檢查（`handover -update`）**：
      - 若使用者輸入 `handover -update`，請抓取 `https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handover/SKILL.md?t=$(date +%s)`，比對遠端 `version` 與本機 `1.1.1`。若有新版（或需同步更新本機 Antigravity 全域技能 `~/.gemini/antigravity/skills/handover/SKILL.md`），先將舊檔備份為 `.bak` 再以 UTF-8 無 BOM 覆蓋更新；若已是最新或無法連線則簡短回報版本狀態，不產生交接檔。

-----

## 結構 A：匯出模式（Wrapping Up & Generating `rules.md` & `project_handover.md`）

當使用者要求打包、匯出、儲存或交接專案時，必須嚴格按照以下固定骨架範本產出兩個檔案（嚴禁省略或合併任何標題）：

### 檔案 1：`rules.md` 固定骨架範本

  - 第 1 行：`# rules`
  - 置頂引用區塊：
    > **【AI 接手執行指令（最高優先級）】** 你正在接手一個開發中的專案（Rust / 網頁程式）。請你嚴格按照以下 3 個步驟順序執行：
    > 
    > 1.  **【載入規則】**：完整讀取並解析本檔案（`rules.md`）下方的所有專案目標、架構型態、環境與介面要求、繼承規則、累加變更明細、已推翻的舊規則、邊界條件與禁忌事項，將它們設為本次對話的最高指導原則。
    > 2.  **【跨檔交叉審查】**：接著讀取同批交接的 `project_handover.md` 裡「所有完整原始碼與設定檔」的每一個檔案，用剛剛建立的規則逐條比對，檢查各個模組之間是否有任何遺漏、潛在 Bug 或違反規則的地方。
    > 3.  **【回報確認】**：在回覆中簡短列出你掌握的核心規則摘要（含禁忌事項），以及逐條對應的程式碼審查結果。 **煞車限制**：完成上述確認並獲得我回覆之前，**絕對不要直接改寫程式碼，也不要生成任何新檔案**。
  - `## 專案目錄結構`（ASCII 樹狀圖）
  - `## 一、 專案核心目標與適用情境`（含動態判斷：單機 / Client-Server 架構定位；隨著專案進展同步演進調整）
  - `## 二、 規則演進與中途推翻／修改的舊規則紀錄`（完整累積保留）
  - `## 三、 Client 端詳細規格與邏輯`（若適用；完整記錄開發環境、使用環境與介面要求；隨著專案進展同步演進，允許增減與刪除過時規格）
  - `## 四、 Server 端詳細規格與邏輯`（若適用；若為單機版則標註略過；完整記錄後端環境與介面要求；隨著專案進展同步演進，允許增減與刪除過時規格）
  - `## 五、 本輪與歷輪累加之對話新增與變更明細 (D-1, D-2...)`
      - `- **打包日期時間**：`（記錄 UTC / Local 時間）
      - `- **本輪使用者**：`（記錄使用者名稱/身分）
      - `- **變更明細累加**：`（完整累加 D-1, D-2... 至本輪最新變更）
  - `## 六、 自我檢查清單 (Self-Check Verification)`（隨著每輪修改同步跟著增減與更新勾選狀態）

### 檔案 2：`project_handover.md` 固定骨架範本

  - 第 1 行：`# project_handover`
  - `## 所有完整原始碼與設定檔`（依目錄結構逐檔列出所有原始碼與設定檔，每個檔案必須 100% 完整寫出，嚴禁使用 `// rest of code omitted` 或 `TODO` 省略）

-----

## 結構 B：接手模式（Resuming from `rules.md` & `project_handover.md`）

When the user uploads `rules.md` and `project_handover.md` (or asks to execute the handover instructions):

1.  **載入規則**：完全解析 `rules.md` 中的架構型態、環境與介面條件、累加變更明細、演進後的規格細節與自我檢查清單。
2.  **跨檔交叉審查**：逐行比對 `project_handover.md` 中的原始碼與規則。
3.  **回報與暫停**：列出掌握的規則摘要與審查結果。
4.  **絕對煞車**：在使用者確認並回覆指示前，**絕對不要改寫程式碼或生成新檔案**。
