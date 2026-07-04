# Agent 作業制度（索引）

本 repo 存放「讓弱模型 session 也能穩定產出」的制度檔。本檔只當索引（上限 150 行），長內容一律放 `agent-docs/` 按需引用。建立於 2026-07-04（Fable 5 session），背景見 `agent-docs/G-letter-to-future-sessions.md`。

## 最小紀律（每個 session 開工先讀這五條）

1. 任務超過 2 步：先寫 todo，第一項固定是「用一句話寫下驗收條件」。之後每步對照 todo，不對照記憶。
2. 重活外包：>200 行的讀取、掃 repo、查網頁、批次改檔、驗證，派便宜 subagent；主對話只收「結論 + 檔案:行號」。
3. 事實只用查證值：模型名抄 `C-model-dispatch.md`；版本用套件管理器；查不到寫「未確認」，不編造。
4. 完成三證據：寫檔 read-back、改碼跑測試或實跑、查證附出處。缺一不說「完成」。
5. 同一子任務失敗兩次即停，走升降級路徑（見 C 檔），不做第三輪。例外：`composer-2.5-fast` 錯一次就升級，不重試。

## 檔案地圖（全部在 `agent-docs/`，用 Read 按需讀取）

| 檔案 | 內容 | 什麼時候讀 |
|---|---|---|
| `A-diagnostics.md` | 此 harness 前三大浪費與錯誤 + 修法 | 想了解制度為何這樣設計時 |
| `C-model-dispatch.md` | 可用模型清單（查證值）、subagent 類型、交辦三要素、回報合約、升降級、驗證不自驗 | 每次要派 subagent 之前 |
| `D-judgment-rubrics.md` | 五大判斷的 rubric 與 checklist，各附正反例 | 拿不定主意時 |
| `E-task-templates.md` | 搜尋/實作/重構/研究/審查 五種交辦範本 | 寫交辦 prompt 時照抄填空 |
| `F-maintenance.md` | 哪些檔可自改、哪些先問、教訓怎麼記、多長要精簡 | 要改制度檔或記教訓時 |
| `G-letter-to-future-sessions.md` | 建制者的交接信：沒問但重要的三件事、退化預防、低信心清單 | 新 session 首次接觸本制度時 |
| `lessons.md` | 踩雷教訓（append-only，一行一條） | 動 shell 前、踩雷後 |
| `backup/` | 被改動檔案的原始備份 | 需要還原時 |

## 常載預算（規則 6）

- 本檔 ≤150 行，只當索引。
- 全域 always-apply 規則：只有 `~/.cursor/rules/00-agent-playbook.mdc`（≤35 行）。
- 其餘規則檔一律 glob 或 description 觸發。always 載入的內容合計不得超過 500 行；新增前先算行數，超過就抽離成 `agent-docs/` 按需檔。

## 部署到其他專案

全域路由規則 `~/.cursor/rules/00-agent-playbook.mdc` 已讓所有專案的 session 都能找到本制度，無需複製檔案。若某專案需要專屬規範，在該專案 `.cursor/rules/` 建 glob 觸發的規則，不要碰全域檔（先問使用者，見 F 檔）。
