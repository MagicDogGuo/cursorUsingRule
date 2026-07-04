# fable — Cursor Agent 作業制度

> 讓 Sonnet、Haiku、Composer 等較弱模型也能穩定產出的可執行制度檔。  
> 建於 2026-07-04（Fable 5 session）。給**人**讀的教學在這份 README；給 **Agent** 讀的索引在 [`AGENTS.md`](AGENTS.md)。

---

## 這是什麼

本 repo **不是**應用程式，而是一套「把高階判斷力外化成規則」的文件庫：

| 問題 | 解法 |
|---|---|
| 弱模型容易失焦、幻覺、浪費 token | 寫死判準、checklist、交辦範本 |
| 長規則塞爆 context | 只常載 27 行路由；細節按需 Read |
| 每個專案都要複製規則 | 一條全域路由指向這個 repo |

設計原則：**規則要具體、可執行、有正反例**；抽象要求等於沒寫。

---

## 目錄結構

```
fable/
├── README.md              ← 你現在看的（給人的教學）
├── AGENTS.md              ← Agent 索引（≤150 行，常載預算內）
├── setup/
│   └── 00-agent-playbook.mdc   ← 全域路由模板（clone 後要手動裝到 ~/.cursor/rules/）
└── agent-docs/
    ├── A-diagnostics.md        前三大浪費與錯誤
    ├── C-model-dispatch.md       模型調度、subagent、升降級
    ├── D-judgment-rubrics.md     五大判斷 rubric
    ├── E-task-templates.md       五種任務交辦範本
    ├── F-maintenance.md          維護協議
    ├── G-letter-to-future-sessions.md  交接信（首次建議人類也讀）
    ├── lessons.md                踩雷教訓（append-only）
    └── backup/                   被改動規則的原始備份
```

**Agent 日常入口**：`AGENTS.md` → 依情境 Read `agent-docs/` 對應檔案。

---

## 怎麼生效（兩層，不用搬到 Cursor 根目錄）

```
任何專案開 Agent session
        │
        ▼
┌───────────────────────────────────────┐
│  ~/.cursor/rules/00-agent-playbook.mdc │  ← alwaysApply: true
│  （每次 session 自動載入，約 27 行）      │
│  · 四條最小紀律                          │
│  · 細節檔的絕對路徑                      │
└───────────────────────────────────────┘
        │ 需要時 Read
        ▼
┌───────────────────────────────────────┐
│  本 repo（AGENTS.md + agent-docs/）    │  ← 按需載入，不塞爆 context
└───────────────────────────────────────┘
```

- **會自動生效的**：`setup/00-agent-playbook.mdc` 裝到 `%USERPROFILE%\.cursor\rules\` 後的四條紀律。
- **不會整包自動塞進去的**：`agent-docs/` 長檔——Agent 派 subagent、拿不定主意、動 shell 前才讀。

**不需要**把整個 `fable` 複製到每個專案根目錄。

---

## `setup/00-agent-playbook.mdc` 是什麼、怎麼用

這是**整套制度生效的關鍵檔**，已納入 GitHub 版控（路徑：`setup/00-agent-playbook.mdc`）。

| | repo 裡的模板 | 本機生效的副本 |
|---|---|---|
| 路徑 | `fable/setup/00-agent-playbook.mdc` | `%USERPROFILE%\.cursor\rules\00-agent-playbook.mdc` |
| 作用 | 備份 + 新機器還原用 | Cursor **每次 session 自動載入** |
| 路徑占位符 | `YOUR_FABLE_ROOT`（需替換） | 替換成你本機 clone 的絕對路徑 |
| 是否 commit | ✅ 要 | ❌ 不要（本機設定，用模板還原） |

**它做兩件事**：常載四條最小紀律；告訴 Agent 細節檔在本 repo 的哪裡（按需 Read）。

**它不會自己生效**——Cursor 只讀 `%USERPROFILE%\.cursor\rules\`，不讀 repo 裡的 `setup/`。clone 下來後必須**手動複製 + 改路徑**（下方步驟）。

### 安裝步驟（Windows PowerShell）

在 fable repo 根目錄執行：

```powershell
# 1. 記住本 repo 的絕對路徑（下一步要用）
$FableRoot = (Get-Location).Path

# 2. 建立 Cursor 規則目錄
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.cursor\rules"

# 3. 複製模板到 Cursor 會讀的位置
Copy-Item "setup\00-agent-playbook.mdc" "$env:USERPROFILE\.cursor\rules\00-agent-playbook.mdc"

# 4. 把占位符 YOUR_FABLE_ROOT 換成實際路徑
(Get-Content "$env:USERPROFILE\.cursor\rules\00-agent-playbook.mdc") `
  -replace 'YOUR_FABLE_ROOT', $FableRoot |
  Set-Content "$env:USERPROFILE\.cursor\rules\00-agent-playbook.mdc" -Encoding UTF8
```

### 安裝步驟（macOS / Linux）

```bash
FABLE_ROOT="$(pwd)"   # 在 fable repo 根目錄執行
mkdir -p ~/.cursor/rules
cp setup/00-agent-playbook.mdc ~/.cursor/rules/00-agent-playbook.mdc
sed -i '' "s|YOUR_FABLE_ROOT|$FABLE_ROOT|g" ~/.cursor/rules/00-agent-playbook.mdc   # macOS
# Linux 用：sed -i "s|YOUR_FABLE_ROOT|$FABLE_ROOT|g" ~/.cursor/rules/00-agent-playbook.mdc
```

### 驗證

1. Cursor → **Settings → Rules**：應看到 `00-agent-playbook`，且 `alwaysApply: true`。
2. 打開 `%USERPROFILE%\.cursor\rules\00-agent-playbook.mdc`，確認檔內**已無** `YOUR_FABLE_ROOT`，全是實際路徑。
3. 在任意專案開新 Agent chat，問：「細節檔 `C-model-dispatch.md` 在哪？」——應指向你 clone 的路徑。

### 搬資料夾 / 換電腦時

只改本機 `%USERPROFILE%\.cursor\rules\00-agent-playbook.mdc` 裡的路徑；或重新從 repo 的 `setup/00-agent-playbook.mdc` 複製一遍再替換。repo 裡的模板**保持** `YOUR_FABLE_ROOT` 占位符，方便別人 clone。

---

## 快速開始（新機器 / 第一次 clone）

### 1. Clone 本 repo

```powershell
git clone <你的-repo-url> C:\path\to\fable
cd C:\path\to\fable
```

路徑隨意，但**記住絕對路徑**——下一步要用。

### 2. 安裝全域路由（必做，否則制度隱形）

照上方 **[`setup/00-agent-playbook.mdc` 用法](#setup00-agent-playbookmdc-是什麼怎麼用)** 整段執行（複製到 `%USERPROFILE%\.cursor\rules\` 並替換 `YOUR_FABLE_ROOT`）。

### 3. 確認 Cursor Rules 已啟用

Cursor → Settings → Rules：確認 User Rules 有開，且能看到 `00-agent-playbook`。

### 4. 30 秒自測

在**任意專案**（不必是 fable）開新 Agent chat，問：

> 你現在遵循哪些作業紀律？細節檔在哪？

若它能答出四條紀律並指向你的 `fable\agent-docs\`，路由正常。

---

## 給任務時怎麼用（給你的三句話）

制度能拉高執行品質，但**需求品質**仍靠你：

1. **附一句可判定真假的驗收條件**  
   好：「`npm test` 全綠，且 `parseDate('2026-01-01')` 回傳 Date 物件。」  
   差：「幫我改善一下。」

2. **長任務拆段**  
   多開短 session，每段收尾存檔；長對話又貴又容易摘要失真。

3. **偶爾抽查**  
   新 session 答不出四條紀律 → 路由斷了，回去檢查第 2 步的路徑。

---

## Agent 該讀哪份檔

| 你的情境 | 讀這份 |
|---|---|
| 第一次接觸制度 | `agent-docs/G-letter-to-future-sessions.md` |
| 要派 subagent | `agent-docs/C-model-dispatch.md` + `E-task-templates.md` |
| 拿不定：升級？完成？問使用者？ | `agent-docs/D-judgment-rubrics.md` |
| 動 PowerShell / shell 前 | `agent-docs/lessons.md` |
| 要改制度或記教訓 | `agent-docs/F-maintenance.md` |
| 想了解為何這樣設計 | `agent-docs/A-diagnostics.md` |

完整地圖見 [`AGENTS.md`](AGENTS.md)。

---

## 推上 Git 備份

本 repo 已 `git init`，首次提交範例：

```powershell
cd C:\path\to\fable
git add README.md AGENTS.md setup/ agent-docs/
git commit -m "Add Cursor agent playbook and documentation"
git remote add origin <你的-repo-url>
git push -u origin master
```

### 建議納入版控

- `README.md`
- `AGENTS.md`
- **`setup/00-agent-playbook.mdc`**（全域路由模板，clone 後還原用）
- `agent-docs/` 全部

### 不要納入版控

- `%USERPROFILE%\.cursor\rules\00-agent-playbook.mdc`（本機已替換路徑的副本；從 `setup/` 重新產生）
- 任何含 token、API key、`.env` 的檔案

### Clone 到新機器後別忘了

1. 執行上方「快速開始」第 2 步（裝全域路由 + 改路徑）
2. 到 Cursor usage 儀表板實測模型額度，回填 `C-model-dispatch.md` 第 1 節的「未確認」項（可選）

---

## 維護與修改

| 想做什麼 | 怎麼做 |
|---|---|
| 記踩雷教訓 | append 到 `agent-docs/lessons.md`（格式見 F 檔） |
| 更新模型 slug | 改 `C-model-dispatch.md` 第 1 節，並在交付摘要列出差異 |
| 改制度規則本身 | 先問自己要不要改；改前先備份到 `agent-docs/backup/`（見 F 檔） |
| 某專案專屬規範 | 在該專案 `.cursor/rules/` 建 glob 規則，**不要**動全域檔 |

詳細協議：`agent-docs/F-maintenance.md`。

---

## 已知限制（誠實條款）

- **C 檔模型分級**：slug 是查證值，但「哪個模型適合哪類任務」尚未在此環境 benchmark。
- **門檻數字**（重試 2 輪、lessons 100 條等）：合理拍板值，用幾個 session 後可調。
- **路由無自動防呆**：路徑錯了、Rules 關了，制度就隱形——需人工抽查。
- **額度計費**：「被導向 Opus 4.8 是否消耗本窗口額度」未確認，建議 usage 儀表板實測。

更多細節：`agent-docs/G-letter-to-future-sessions.md` 第三節。

---

## 授權

個人備份用途；內容可自由修改，改動請遵守 `F-maintenance.md` 的備份流程。
