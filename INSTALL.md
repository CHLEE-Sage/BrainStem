# INSTALL.md — BrainStem 安裝提示詞（給 AI Agent 讀）

> **使用者：** 把這整個 repo 放進你的知識庫後，對你的 AI agent 說：
> 「讀 INSTALL.md，幫我安裝 BrainStem。」
>
> **Agent：** 以下是你的安裝劇本。逐步執行，遇到「⛔ 先問」的地方一定要停下來問使用者，不要自作主張。

---

## 你要安裝的東西是什麼

BrainStem 是一套 file-based 的長期記憶架構。安裝 = 在使用者的知識庫裡鋪好一組資料夾與種子檔，讓任何 AI agent 開場能讀到使用者的脈絡、做完能寫回進度。核心鐵律：**記憶活在檔案裡，不活在 AI 裡。**

## 安裝前的鐵則

- ⛔ **絕不覆蓋既有檔案。** 每寫一個檔前，先檢查是否已存在；若已存在，停下來問使用者要「跳過 / 合併 / 改名備份」，不要直接蓋。
- ⛔ **不確定就問。** 路徑、資料夾名、要不要建某層——有疑問先問，不要猜。
- 安裝是可逆的：你只新增檔案與資料夾，不刪、不改使用者既有內容。

---

## Step 0 — 探勘現況

1. 列出使用者知識庫的現有頂層資料夾結構。
2. 判斷：使用者是否已經有類似的東西？（例如已有 `about-me`、`AGENTS.md`、某種 project 資料夾、某種 MOC/index）
3. 把你的觀察講給使用者聽，並確認知識庫的根目錄路徑。

⛔ **先問：** 「我偵測到你已有 X、Y。BrainStem 要新增的是 A、B、C。我建議這樣對應 / 共存，你同意嗎？」

---

## Step 1 — 決定資料夾配置（與使用者既有結構對齊）

BrainStem 預設四個角色，但**資料夾名稱讓使用者決定**（配合他既有的命名）：

| 角色 | 預設名 | 放什麼 |
|---|---|---|
| Agent 整合層 | `agentknowledgeinte/` | kernel、地圖、AGENTS.md、status 母模板 |
| 會完成的 Project | `P01-project/` | 各專案的 `status.md`（動態工作台） |
| 情報流提示詞 | `06-Scheduledactivities/` | scheduled work 的提示詞 |
| 收件匣 | `Z01-new/` | scheduled 成品的審核暫存區 |
| 知識倉庫 | 使用者既有的主題 folder | 沉澱下來的可重用知識（不新建，用既有的） |

⛔ **先問：** 把上表給使用者，問每個角色他要用「預設名」還是「對應到他既有的某個資料夾」。記下他的決定，後續所有路徑用他確認的名稱。

---

## Step 2 — 鋪資料夾骨架

依 Step 1 確認的名稱，建立缺少的資料夾（已存在的跳過）。至少要有：Agent 整合層、Project 層、（可選）情報流與收件匣。知識倉庫用使用者既有的，不另建。

---

## Step 3 — 放入種子檔（從 templates/ 複製，逐檔確認）

對以下每個檔：先檢查目標位置是否已存在 → 不存在才放 → 已存在則⛔先問。

1. `templates/about-me.md` → `<Agent整合層>/about-me.md`
   - 放完後，**訪談使用者填空**：他是誰、本業、當前重心、合作偏好、邊界。一次問幾個，別一次倒完。他不想現在填的欄位，保留 `<佔位>`。
2. `templates/PROJECT-RADAR.md` → `<Agent整合層>/PROJECT-RADAR.md`（若使用者已有 MOC，問要不要併用既有的）
3. `templates/AGENTS.md` → `<Agent整合層>/AGENTS.md`
   - 把檔內的 `<佔位>` 換成 Step 1 確認的實際資料夾名與檔名。
4. 建立 `<Agent整合層>/T-template/`，再把 `templates/_TEMPLATE-status.md` → `<Agent整合層>/T-template/_TEMPLATE-status.md`
5. `templates/project-instructions.md` → `<Agent整合層>/project-instructions.md`
   - 把檔內路徑佔位換成實際路徑。告訴使用者：這份要貼進他 AI 工具的 Project instructions 設定，不是只放著。
6. `templates/SCHEDULED-FLOW.md` → `<情報流資料夾>/SCHEDULED-FLOW.md`（若使用者不用情報流，可跳過）

---

## Step 4 — 建立第一個 Project（驗收用）

問使用者：現在有沒有一個正在進行的專案，可以拿來建第一張 `status.md`？

- 有 → 複製 `_TEMPLATE-status.md` 到 `<Project層>/<該專案>/status.md`，協助他填「一句話 / 與重心的連結 / 背景」，動態三段（進度/下一步/卡點）留給他補。
- 沒有 → 跳過，告訴他之後要建時複製母模板即可。

---

## Step 5 — 收尾報告

印一份「安裝完成」摘要給使用者，包含：

1. 建了哪些資料夾、放了哪些檔（實際路徑）。
2. **使用者現在要手動做的事：**
   - 把 `project-instructions.md` 的內容貼進他 AI 工具（Cowork / Chat Project 等）的 instructions 設定。
   - 開一個「掛載知識庫」的 Project（不要用裸對話，否則 agent 讀不到這些檔）。
   - 填完 `about-me.md` 還沒填的欄位。
   - （若適用）把跨 agent 用的 `AGENTS.md`，在 Claude 端用 `CLAUDE.md` 第一行 `@AGENTS.md` import 接上。
3. **下一步建議：** 實跑一輪——開新 session、讓 agent 讀 about-me + status、做點事、收尾寫回 status，驗證交接是否順。

---

## 安裝後的維運鐵則（提醒使用者）

- 記憶活在檔案裡：別期待 agent「自己記得」，它是被指令叫去「讀檔」。
- 開 Project 一定掛載知識庫，不要開裸對話。
- about-me 是 SSoT；其他地方用指標指過去，不要複製事實副本（副本一定會 drift）。
- 想懂背後的設計判斷，讀 `docs/ARCHITECTURE.md` 與 `docs/MENTAL-MODEL.md`。
