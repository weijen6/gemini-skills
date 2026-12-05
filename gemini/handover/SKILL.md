---
name: handover
description: 支援自動安裝至 Antigravity IDE 全域技能目錄，透過明確指令（handover save / handover load）與防呆路由機制，產生「雙檔分離」架構的專案交接檔（rules.md 靜態基底規格檔 + project_handover.md 動態原始碼檔）：原始碼全部放在 project_handover.md（100% 完整寫出，嚴禁省略），其餘所有內容（引導指令、專案目錄樹、完整開發規格與規則、自動動態適應單機或 Client-Server 架構、環境與介面要求、歷輪與本輪累加之變更明細含打包時間與使用者身份、自我檢查清單）全部放在 rules.md；或在接手時執行帶有煞車限制的跨檔審查。
metadata:
  author: 得翼科技有限公司 (weijen6)
  version: "1.2.0"
  updated: "2026-12-05"
  repo: https://github.com/weijen6/gemini-skills
  raw_url: https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handover/SKILL.md
---

# 專案雙檔交接與防漏接力機制 (Anti-Drift Dual-File Handover Edition)

- **Author:** 得翼科技有限公司 (`weijen6`)
- **Version:** `1.2.0` (`2026-12-05`)
- **GitHub:** `https://github.com/weijen6/gemini-skills`

## 核心鐵律與防呆操作紀律

### 0. 初次自動安裝至全域技能目錄（First-Time Global Self-Installation）

- 當使用者貼上本技能的上游網址（`raw_url`）並要求安裝此技能（例如「安裝這個技能」、「install」），且本機全域目錄 `~/.gemini/antigravity/skills/handover/SKILL.md` 尚未存在時：
- **若具備終端機執行權限（Antigravity IDE 環境）：** 立即執行對應作業系統的指令，自動建立全域技能資料夾並以 UTF-8 無 BOM 下載儲存最新版的 `SKILL.md`：
  - **Windows (PowerShell)：**
    ```powershell
    $dir = "$env:USERPROFILE\.gemini\antigravity\skills\handover"
    New-Item -ItemType Directory -Force -Path $dir | Out-Null
    $url = "https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handover/SKILL.md?t=$([DateTimeOffset]::UtcNow.ToUnixTimeSeconds())"
    $content = (Invoke-WebRequest -Uri $url -UseBasicParsing).Content
    [System.IO.File]::WriteAllText("$dir\SKILL.md", $content, [System.Text.UTF8Encoding]::new($false))
    ```
  - **macOS / Linux (Bash)：**
    ```bash
    mkdir -p ~/.gemini/antigravity/skills/handover && curl -fsSL "https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handover/SKILL.md?t=$(date +%s)" -o ~/.gemini/antigravity/skills/handover/SKILL.md
    ```
- 確認檔案建立且非空後，回報 `handover` 已成功安裝至全域技能目錄（本輪安裝動作不產出專案交接檔）。
- **若處於無本機終端機權限的純網頁環境（如網頁版 Gemini）：** 直接顯示上述一鍵安裝指令供使用者貼上本機終端機執行。

### 1. 指令優先級與防呆路由樹（Command Routing & Fail-Safe Priority）

為徹底杜絕模式誤判，必須嚴格依照以下順序判定執行模式（支援空格與連字號容錯）：

1. **版本更新（`handover -update` / `handover update`）**：
   - 抓取 `https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handover/SKILL.md?t=$(date +%s)`，比對遠端 `version` 與本機 `1.2.0`。
   - 若有新版（或需同步更新本機 Antigravity 全域技能 `~/.gemini/antigravity/skills/handover/SKILL.md`），先將舊檔備份為 `.bak` 再以 UTF-8 無 BOM 覆蓋更新；若已是最新或無法連線則簡短回報版本狀態，不產生交接檔。
2. **初次安裝（貼上 `raw_url` 並要求安裝）**：
   - 執行第 0 點安裝流程，不產生交接檔。
3. **明確交付存檔（`handover save` / `handover -save` /「打包交接」/「匯出交接檔」）**：
   - **最高優先級覆蓋**：一旦觸發此指令，**強制採用本技能的雙檔架構（`rules.md` + `project_handover.md`），嚴格忽略工作區內 `AGENTS.md`、`CLAUDE.md` 或舊有 `handoff.md` 所定義的單檔交接流程**。
   - 即使對話前期曾上傳過舊版交接檔，只要本輪下達 `handover save`，一律強制進入 **結構 A（交付模式）**。
4. **明確接手讀檔（`handover load` / `handover -load` / 剛上傳 `rules.md` 與 `project_handover.md` 且無存檔指令）**：
   - 強制進入 **結構 B（接手模式）**，先執行雙向指紋校驗，通過後載入規則、交叉審查原始碼，回報摘要後**強制煞車暫停**。
5. **無參數模糊狀態防呆（僅輸入 `handover` 或「交接」且狀態有歧義時）**：
   - **嚴禁擅自猜測執行！** 立即暫停並輸出單選確認提示，等待使用者回覆後再執行：
     > 偵測到目前工作區或對話狀態存在多種可能，請確認要執行的 `handover` 模式：
     > 1. **`handover save`**：打包匯出最新雙檔（`rules.md` + `project_handover.md`）
     > 2. **`handover load`**：載入交接檔並執行跨檔審查與煞車暫停

### 2. 雙檔職責與首行 H1 命名鎖定（Dual-File & H1 Lock）

- **`rules.md`（完整規格、引導與交接書）**：**第一行強制為 `# rules`**（防止下載器自動加上專案名稱前綴導致檔名錯誤）。放置除了原始碼以外的所有內容，嚴禁合併或省略任何區段。
- **`project_handover.md`（純原始碼與設定檔）**：**第一行強制為 `# project_handover`**。**僅放置「所有完整原始碼與設定檔」**（每個檔案必須 100% 完整寫出，嚴禁使用 `// rest of code omitted` 或 `TODO` 省略）。除此之外，不得夾雜規則長文。

### 3. 防截斷打包、排除黑名單與雙向指紋校驗紀律

- **嚴禁在對話中傾印原始碼與長文**：絕對不能直接把整份規則或原始碼貼在對話氣泡（Chat）中，避免觸及 Token 限制與畫面雜亂。
- **IDE 環境防截斷強制腳本化**：當處於具備本機終端機權限的 IDE（如 Antigravity）執行 `handover save` 時，**嚴禁由模型逐行輸出長篇原始碼**；必須透過程式腳本（PowerShell / Python / Node.js）直接讀取磁碟真實原始碼檔案並拼接寫入 `project_handover.md`（UTF-8 無 BOM），從物理層面 100% 杜絕 Token 截斷與人為省略。無本機終端機權限的純網頁環境才由模型直接生成雙檔。
- **強制排除黑名單與大檔標註（Anti-Bloat & Secret Filter）**：
  - 打包時必須**自動排除**非原始碼目錄、編譯產物、二進位檔與敏感設定：`.git/`、`target/`、`node_modules/`、`dist/`、`build/`、`__pycache__/`、所有二進位／媒體／壓縮檔（`.exe`, `.dll`, `.so`, `.dylib`, `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.ico`, `.woff`, `.woff2`, `.ttf`, `.pdf`, `.zip`, `.tar`, `.gz`, `.bak`）、以及環境與憑證檔（`.env`, `.env.*`, `*.pem`, `*.key`, `credentials.json`）。
  - **超大單一文字檔（> 500 KB）**：仍須 100% 完整寫入（嚴禁截斷），但必須在 `rules.md` 目錄樹與完成報告中特別標註其位元組大小。
  - **資安掃描**：匯出前必須掃描確認所有收錄檔案無明碼密碼、API Token 或私鑰外洩。
- **跨檔雙向完整性指紋鎖定（Checksum & File Count Lock）**：
  - 產出雙檔後，必須精確統計 `project_handover.md` 的**「收錄原始碼檔案總數」**、**「總行數」**與**「總位元組數 (Bytes)」**，並回寫登記於 `rules.md` 第五點的打包資訊區。
  - 接手端執行 `handover load` 時，必須先比對實際讀取到的 `project_handover.md` 檔案數與行數是否與 `rules.md` 記載完全一致；**若發生不符（表示檔案遭截斷或雙檔版本錯配），必須立即發出紅燈警報並中止載入**。
- **雙純文字檔案原則**：匯出時必須分別產生獨立的 `rules.md` 與 `project_handover.md`。嚴禁打包成 `.zip` 檔案，也嚴禁將兩者合併為單一檔案。

### 4. 架構動態適應（單機 vs Client-Server）

- 產出交接檔前，必須先判斷當前專案是**單機應用程式（Standalone Desktop / CLI / Script / Web App）還是具備前後端 / Client-Server 架構**。
- 若為單機專案，`rules.md` 中的第三點改為對應的「核心模組與系統架構詳細規格」，並在第四點明確標註「單機專案，略過 Server 端規格」；若為 Client-Server 專案，則必須完整包含 Client 與 Server 端詳細規格，嚴禁合併。

### 5. 環境與介面要求全面記錄（允許動態調整）

- 在 `rules.md` 的 **Client 端**與 **Server 端**（或單機核心模組）詳細規格與邏輯中，必須完整記錄對話中所提到的所有**開發環境**、**使用環境**、**介面要求**等條件細節。
- **允許隨專案進展彈性調整與刪減**：若因專案需求變更、架構重構或規則推翻而不再需要的舊規格、舊欄位或舊邏輯，可以隨專案進展自由增減、修改或刪除，不必強行保留過時的設計。

### 6. 規格隨每輪修改同步演進與增減（Dynamic Refactoring）

- 每當專案有新修改、增減功能或調整邏輯時，`rules.md` 中的**「專案核心目標」**、**「Client/Server 規格」** 以及 **「自我檢查清單 (Self-Check Verification)」** 必須跟著同步修改、增減或重構，確保交接檔記載的是當前最新且正確的狀態。

### 7. 歷輪變更明細累加、滾動歸檔壓縮與時人／Git 基準記錄

- **打包基準資訊歸位**：`rules.md` 第五點開頭必須精準記錄：**打包日期時間 (UTC/Local)**、**本輪使用者名稱/身分**、**Git 基準快照**（若為 Git 倉庫，記錄 Branch 名稱、短 Commit HEAD 與未提交變更數；非 Git 則標註 `N/A`），以及**跨檔完整性指紋**（`project_handover.md` 之收錄檔案總數、總行數、總 Bytes）。
- **歷輪變更明細累加與滾動歸檔壓縮（Rolling Compaction）**：
  - 必須**累加**先前檔案中的所有歷史變更明細，並在下方追加當前對話的新變更（`D-1`, `D-2`, `D-3`...）。
  - **近 5 輪完整保留 + 早期里程碑摘要**：最近 5 輪（例如 `D-16` ~ `D-20`）必須完整保留逐條變更明細；超過 5 輪的更早期紀錄（如 `D-1` ~ `D-15`）自動收斂折疊為「早期里程碑總結（Archive Summary）」，保留關鍵架構演進與版本號，以節省 Context Token 並防止注意力漂移。

-----

## 結構 A：交付模式（`handover save` — 生成 `rules.md` & `project_handover.md`）

當執行 `handover save` 時，必須嚴格按照以下固定骨架範本產出兩個檔案（嚴禁省略或合併任何標題）：

### 檔案 1：`rules.md` 固定骨架範本

- 第 1 行：`# rules`
- 置頂引用區塊：
  > **【AI 接手執行指令（最高優先級）】** 你正在接手一個開發中的專案（Rust / 網頁程式）。請你嚴格按照以下 3 個步驟順序執行：
  > 
  > 1. **【校驗與載入規則】**：先核對同批交接的 `project_handover.md` 檔案數與行數是否與本檔第五點記載的「跨檔完整性指紋」完全吻合（不符則立刻報錯中止）；吻合後完整讀取並解析下方的所有專案目標、架構型態、環境與介面要求、繼承規則、累加變更明細、已推翻的舊規則、邊界條件與禁忌事項，將它們設為本次對話的最高指導原則。
  > 2. **【跨檔交叉審查】**：接著讀取 `project_handover.md` 裡「所有完整原始碼與設定檔」的每一個檔案，用剛剛建立的規則逐條比對，檢查各個模組之間是否有任何遺漏、潛在 Bug 或違反規則的地方。
  > 3. **【回報確認】**：在回覆中簡短列出你掌握的核心規則摘要（含禁忌事項），以及逐條對應的程式碼審查結果。 **煞車限制**：完成上述確認並獲得我回覆之前，**絕對不要直接改寫程式碼，也不要生成任何新檔案**。
- `## 專案目錄結構`（ASCII 樹狀圖，排除黑名單目錄，超大文字檔標註大小）
- `## 一、 專案核心目標與適用情境`（含動態判斷：單機 / Client-Server 架構定位；隨著專案進展同步演進調整）
- `## 二、 規則演進與中途推翻／修改的舊規則紀錄`（完整累積保留）
- `## 三、 Client 端詳細規格與邏輯`（若適用；完整記錄開發環境、使用環境與介面要求；隨著專案進展同步演進，允許增減與刪除過時規格）
- `## 四、 Server 端詳細規格與邏輯`（若適用；若為單機版則標註略過；完整記錄後端環境與介面要求；隨著專案進展同步演進，允許增減與刪除過時規格）
- `## 五、 本輪與歷輪累加之對話新增與變更明細 (D-1, D-2...)`
  - `- **打包日期時間**：`（記錄 UTC / Local 時間）
  - `- **本輪使用者**：`（記錄使用者名稱/身分）
  - `- **Git 基準快照**：`（記錄 Branch、短 Commit HEAD 與未提交變更狀態，非 Git 則標註 `N/A`）
  - `- **跨檔完整性指紋**：`（記錄 `project_handover.md` 之收錄檔案總數、總行數、總 Bytes）
  - `- **變更明細累加**：`（早期里程碑摘要 + 近 5 輪完整 D-X 明細至本輪最新變更）
- `## 六、 自我檢查清單 (Self-Check Verification)`（隨著每輪修改同步跟著增減與更新勾選狀態）

### 檔案 2：`project_handover.md` 固定骨架範本

- 第 1 行：`# project_handover`
- `## 所有完整原始碼與設定檔`（依目錄結構逐檔列出所有未排除之原始碼與設定檔，每個檔案必須 100% 完整寫出，嚴禁使用 `// rest of code omitted` 或 `TODO` 省略）

### 交付完成強制回報格式（`handover save` 收尾確認）

雙檔生成並驗證完成後，**嚴禁在對話中貼出程式碼**，必須在對話框輸出以下精簡確認報告：

- **執行模式確認**：明確標示 `✅ 已透過 handover save 雙檔技能完成交付（已忽略工作區舊單檔流程）`
- **雙檔產出明細**：列出 `rules.md` 與 `project_handover.md` 的產出位置、檔案大小（Bytes）、總行數以及收錄的原始碼檔案總數
- **本輪版本與 Git／時人紀錄**：標明本次累加的變更編號（如 `D-X`）、UTC / Local 打包時間與 Git 基準快照
- **完整性與資安自檢**：確認 `100% 無省略`、`跨檔指紋 1:1 吻合`、`無 zip 壓縮`、`排除黑名單與機敏資訊掃描零檢出`

-----

## 結構 B：接手模式（`handover load` — 載入雙檔並執行煞車審查）

當執行 `handover load` 或使用者上傳 `rules.md` 與 `project_handover.md` 時：

1. **雙向完整性指紋校驗**：第一時間比對 `project_handover.md` 的實際檔案總數與總行數是否與 `rules.md` 第五點記載的「跨檔完整性指紋」完全一致；**若不吻合，立刻輸出紅燈警報並中止後續動作**。
2. **載入規則**：完全解析 `rules.md` 中的架構型態、Git 基準快照、環境與介面條件、累加變更明細、演進後的規格細節與自我檢查清單。
3. **跨檔交叉審查**：逐行比對 `project_handover.md` 中的原始碼與規則，核對檔案數量與規則紅線。
4. **回報與暫停**：列出掌握的核心規則摘要（含禁忌事項）與逐條審查結果。
5. **絕對煞車**：在使用者確認並回覆指示前，**絕對不要改寫程式碼或生成新檔案**。
