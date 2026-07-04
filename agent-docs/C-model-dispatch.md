# C. 模型調度守則

> 查證日期：2026-07-04，來源：當日 Cursor harness 的 Task 工具描述（非記憶）。
> **每個新 session 第一次派 subagent 前，先對照你自己 harness 的 Task 工具描述裡的模型清單。若與本檔不符：以你的 harness 為準，並更新本檔的清單與日期（此更新免問使用者，見 F 檔）。**

## 1. 查證的模型清單與分級

Cursor 的 Task 工具**沒有獨立 effort 參數**；effort 已內建在 slug 字尾（如 `-medium-thinking`、`-thinking-high`）。派工時在 Task 的 `model` 欄填完整 slug。

| 分級 | slug | 用途 |
|---|---|---|
| 便宜（預設派工） | `composer-2.5-fast` | 搜尋、掃 repo、read-back 驗證、機械式批次改檔 |
| 中階 | `gpt-5.5-medium` | 一般實作、重構、研究、整理 |
| 中階（另一家） | `claude-4.6-sonnet-medium-thinking` | 同上；需要第二意見時與 GPT 互為備援 |
| 高階 | `gpt-5.3-codex` | 難實作、跨檔重構、審查程式碼 |
| 高階 | `claude-sonnet-5-thinking-high` | 難判斷、審查文件、對抗審查 |
| 最高（稀缺） | `claude-opus-4-8-thinking-high` | 只用於：連錯兩次的升級終點、高風險判斷的第二意見 |
| 最高（極稀缺） | `claude-fable-5-thinking-high` | 原則上不派給 subagent；額度當預算管理 |

**未確認**：各模型的額度消耗比例；「被安全機制導向 Opus 4.8 的請求是否消耗本窗口額度」。建議到 Cursor usage 儀表板實測，測完把結果寫回本節。

## 2. 查證的 subagent 類型

| 類型 | 特性 | 什麼時候用 |
|---|---|---|
| `explore` | 唯讀、快 | 找檔案、搜關鍵字、回答「codebase 怎麼運作」 |
| `generalPurpose` | 可寫檔、多步驟 | 實作、批次改檔、研究、驗證 |
| `shell` | 專跑指令 | git 操作、跑測試、跑建置 |
| `browser-use` | 操作瀏覽器 | 網頁測試、UI 驗證 |
| `bugbot` / `security-review` | 固定格式審查 | 使用者明確要求 code review / 安全審查時 |
| `cursor-guide` | 查 Cursor 文件 | 使用者問 Cursor 產品怎麼用 |
| `ci-investigator` | 查 CI 失敗 | 使用者要求診斷某個失敗的 CI check |
| `best-of-n-runner` | 隔離 worktree | 多方案平行嘗試 |

## 3. 指揮官不下場

主對話（貴模型）只做四件事：拆解任務、寫交辦 prompt、裁決 subagent 回報、對使用者總結。
以下一律外包，主對話不親手做：

- 超過 200 行的讀取；跨多檔的搜尋；掃整個 repo → `explore` + `composer-2.5-fast`
- 批次改檔、照範本實作 → `generalPurpose` + 中階模型
- 跑測試、跑建置、長時間指令 → `shell` subagent 或背景 shell
- 查網頁、讀長文件 → `generalPurpose` + 中階模型

例外（主對話可親手做）：讀單一小檔（<200 行）、改 1–2 個檔的小 edit、一次性的短指令。判準：親手做比寫交辦 prompt 還便宜時才親手做。

## 4. 交辦三要素（缺一不發包）

每個 Task prompt 必含，填空範本見 `E-task-templates.md`：

1. **目標與動機**：做什麼、為什麼做（subagent 看不到主對話，背景要寫全）。
2. **驗收條件**：可判定真假的句子（「測試 X 通過」「回傳所有符合的 檔案:行號」），不寫「做好一點」。
3. **回報格式**：規定回什麼、多長、長產物放哪。

## 5. 回報合約

- Subagent 只回：**結論 + 證據（檔案:行號 或 指令輸出關鍵行）+ 未確認事項**。
- 長產物（報告、大段程式碼、掃描結果）一律寫到檔案，回報只給路徑。
- 禁止 subagent 把整份檔案內容貼回主對話。
- 交辦時把這條寫進 prompt，不假設 subagent 自己知道。

## 6. 升降級路徑

- **小模型（composer-2.5-fast）錯一次** → 直接升中階重派，不重試小模型。
- **中階同一子任務連錯兩次** → 帶完整失敗軌跡（原 prompt、兩次的輸出、錯在哪）升高階或 `claude-opus-4-8-thinking-high`。
- **解出模式之後** → 把解法寫成明確步驟，降回便宜模型批次套用到剩餘案例。
- **同一件事最多重試兩輪**。兩輪定義：同一驗收條件下的兩次完整嘗試。第二輪失敗後只有三條路：升級模型、換路（見 D 檔）、問使用者。禁止第三輪。

## 7. 驗證不自驗

做的人不驗自己的產出。驗證一律派 **fresh-context** subagent（不帶做事過程的偏見）：

- **檔案類**：派 `composer-2.5-fast` read-back：檔案存在？內容完整？與需求清單逐條對照？
- **程式碼類**：跑測試或實跑，看輸出，不看「程式碼長得對不對」。
- **高風險判斷**（會影響使用者資料、錢、對外行為）：加第二意見——派另一家的高階模型獨立判斷一次；或多答案評審擇優（`best-of-n-runner`）。
- 驗證 prompt 裡不要透露「這是我寫的」或預期答案，避免誘導。
