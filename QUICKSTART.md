# QUICKSTART — 人類 5 分鐘上手

不想讓 agent 自動裝、想自己手動鋪？照這五步。

## Step 1 — 放資料夾（2 分鐘）

在你的知識庫（Obsidian Vault 或任何 markdown 資料夾）建這幾個：

- 一個「Agent 整合層」資料夾（建議 `agentknowledgeinte/`）—— 放記憶核心。
- 一個「Project 層」資料夾（建議 `P01-project/`）—— 放各專案的動態狀態。
- （可選）情報流提示詞區 + 收件匣，如果你有每日 scheduled 任務。
- 知識倉庫用你**既有的**主題資料夾，不用新建。

## Step 2 — 放種子檔（1 分鐘）

把 `templates/` 裡的檔複製到 Agent 整合層；另外建立 `T-template/` 子資料夾放 status 母模板：

- `about-me.md` —— 你的 kernel
- `AGENTS.md` —— 跨 agent 共用契約
- `PROJECT-RADAR.md` —— 專案地圖（已有 MOC 就用你的）
- `templates/_TEMPLATE-status.md` → `T-template/_TEMPLATE-status.md` —— 狀態母模板
- `project-instructions.md` —— 等下要貼進工具設定

## Step 3 — 填 about-me（2 分鐘，最重要）

打開 `about-me.md`，把 `<佔位>` 換成你的：你是誰、本業、**當前重心**、合作偏好、邊界。

這是整套的地基。它要**小而穩**（一頁內、幾個月才改一次）。會變的細節別塞進來，放到 Project Radar 或各 status。

## Step 4 — 接上工具

- 把 `project-instructions.md` 的內容**貼進**你 AI 工具（Cowork / Chat Project）的 instructions 設定。
- 開一個 **Project 並掛載你的知識庫**。⚠️ 重點：不要開裸對話，否則 agent 讀不到你的檔。
- Claude Code / Codex：在 `CLAUDE.md` 第一行寫 `@AGENTS.md`，把共用契約 import 進來。

## Step 5 — 跑第一輪驗收

1. 開新對話，看 agent 有沒有照 instructions 開場讀 about-me。
2. 挑一個正在做的專案，複製 `_TEMPLATE-status.md` 建一張 `status.md`，填現況。
3. 做點事，收尾時讓 agent 把進度寫回 status。
4. 關掉、重開新對話，看它能不能從 status 無縫接上。

接得上 = 你裝對了。🎉

---

**卡住了？** 讀 `docs/ARCHITECTURE.md`（完整架構）或 `docs/MENTAL-MODEL.md`（為什麼這樣設計）。
