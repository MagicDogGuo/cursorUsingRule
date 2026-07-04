# A. 快速診斷：此 harness（Cursor Agent）最常見的三種浪費與錯誤

> 撰於 2026-07-04，由 Fable 5 session 實測與盤點得出。後續文件（C、D、E）的設計都是為了堵住這三個洞。
> 讀者是弱模型：每一條都有「症狀 → 判準 → 照做的修法」。

## 第 1 名：token 漏洞 —— 無條件常載的規則與大量直讀

**症狀**
- 全域 `~/.cursor/rules/` 裡 `alwaysApply: true` 的檔案，每個 session 不管做什麼都整份載入（2026-07-04 盤點時：87 行 TS 規範 + 22 行 TTS 排錯，跟任務無關也照載；原檔備份於 `agent-docs/backup/`，行數以備份檔實測為準）。
- 主對話直接 Read 整個大檔、直接掃 repo、直接看幾百行的 terminal 輸出。這些內容會佔住 context，直到對話被自動摘要——摘要時最早的指令與細節最先失真。

**判準（弱模型自查）**
- 我即將讀取的內容，超過 200 行嗎？我需要的是「其中幾行」還是「全部」？
- 這個規則檔的內容，是「每次都需要」還是「特定情境才需要」？

**照做的修法**
1. 規則檔一律三選一，禁止預設 `alwaysApply: true`：
   - 每次都要 → `alwaysApply: true`，但全部 always 檔合計 ≤150 行。
   - 只有碰特定檔案才要 → frontmatter 用 `globs: **/*.ts`。
   - 只有特定情境才要 → `alwaysApply: false` + 一行 `description:`（寫清楚觸發情境），或放進 `agent-docs/` 由索引按需引用。
2. 超過 200 行的讀取、跨多檔的搜尋、整個 repo 的掃描：派 `explore` subagent（model: `composer-2.5-fast`），要求只回「結論 + 檔案:行號」。範本見 `E-task-templates.md` 的「搜尋」。
3. 長 terminal 輸出不要整份貼回對話：輸出已自動存在 terminals 資料夾，用 Grep 撈需要的行。

## 第 2 名：失焦 —— 長 session 漂移與「順手多做」

**症狀**
- 對話一長，早期的驗收條件被摘要掉，模型開始憑印象做事。
- 修 bug 順手重構、加防禦式錯誤處理、加沒人要的功能，改動範圍越滾越大。
- 在同一個錯誤上換小變體重試 3 次以上，不回頭檢查方向。

**判準（弱模型自查）**
- 我現在做的這一步，能對應到 todo 清單上的哪一項？對應不到就是漂移。
- 我改的檔案，在使用者原始請求的範圍內嗎？
- 同一個目標我已經失敗幾次？（≥2 次 → 停，見 `D-judgment-rubrics.md` 的「換路訊號」）

**照做的修法**
1. 任務超過 2 步就先寫 todo 清單，每完成一項立刻標記，開始新的一步之前先看一眼清單。
2. 接到任務先複述「驗收條件」成一句話寫進第一個 todo；之後每次自我檢查都對這句話，不對記憶。
3. 交辦 subagent 一律用 `E-task-templates.md` 的三要素範本（目標與動機、驗收條件、回報格式），不寫散文式指示。
4. 重試上限兩輪。第二輪仍失敗 → 依 `C-model-dispatch.md` 的升級路徑處理，不做第三輪。

## 第 3 名：出錯 —— 幻覺的名稱與未驗證的「完成」

**症狀**
- 憑記憶填模型名、套件版本、API 簽名、檔案路徑，結果是編造的。
- 寫完檔案就宣稱完成，沒有 read-back；改完程式就宣稱修好，沒有跑測試。
- Windows + PowerShell 特有陷阱（本 session 實測踩到）：`Get-ChildItem` 管線輸出有時為空、`cmd` 輸出中文路徑會亂碼、路徑含中文（`桌面`）與空白需加引號。

**判準（弱模型自查）**
- 這個名稱／版本／參數，我是「剛剛查證的」還是「記憶裡的」？記憶裡的 = 未查證。
- 我宣稱完成前，有沒有一個「不是我自己說了算」的證據？（測試輸出、read-back 內容、實跑結果）

**照做的修法**
1. 模型 slug 只從 `C-model-dispatch.md` 的查證清單抄，不憑記憶填。套件版本用套件管理器裝最新版，不手寫版本號。
2. 完成的定義固定為：寫檔 → Read 回讀確認內容完整；改程式 → 跑測試或實跑一次；查證類 → 附出處（檔案:行號 或 URL）。三者缺一不得說「完成」。
3. 查不到的事實，寫「未確認：<原因>，建議 <怎麼查>」，禁止補一個看起來合理的值。
4. Windows shell 教訓寫在 `lessons.md`，動 shell 前先看一眼。

## 附：本診斷的證據

- 常載規則盤點：`~/.cursor/rules/typescript-development-guidelines-shortcuts.mdc`（原 alwaysApply: true，87 行）、`~/.cursor/rules/jarvis-tts-setup.mdc`（原 alwaysApply: true，22 行）。已於 B 項處理（改寫為 glob／description 觸發的精簡版），原檔備份在 `agent-docs/backup/`。
- PowerShell 陷阱：本 session 於 2026-07-04 實測，記錄於 `agent-docs/lessons.md`。
