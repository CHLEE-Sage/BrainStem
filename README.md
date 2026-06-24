# 🧠 BrainStem — 讓你的 AI 不再失憶的長期記憶架構

> 「不要去連接 AI 的大腦，給它們一本共讀的書。」

**版本 v0.1.1** ｜ 一套 file-based、tiered 的 context engineering 架構 ｜ 不綁任何廠商、不提供雲端服務、資料主權留在你自己手上

---

## 你是不是也有這個問題？

- 每次換對話、換工具，都要重新跟 AI 自我介紹一次。😮‍💨
- 早上跟 AI 討論到一半，下午回來它一臉空白，彷彿沒發生過。
- 同一件事在三個 AI 工具裡講三遍，結果三個版本還不一樣。
- 試過各種「記憶外掛」，要嘛要上雲、要嘛綁死某一家、要嘛你根本不知道資料流去哪。

**這不是你的錯，也不是 AI 不夠聰明。** 是因為幾乎沒人告訴你一個關鍵事實：

> **AI 沒有長期記憶。記憶不存在 AI 裡——它存在你維護的檔案裡，AI 只是每次「來讀一遍」。**

BrainStem 就是把這件事做對的一套現成架構。

---

## BrainStem 幫你做到什麼（Before → After）

| 沒有 BrainStem | 用了 BrainStem                                 |
| ------------ | -------------------------------------------- |
| 每次重新自我介紹     | AI 開場自動知道「你是誰、在做什麼、做到哪」                      |
| 換工具就斷線       | Chat / Cowork / Codex / 自架 agent **共讀同一套記憶** |
| 記憶散落、各說各話    | **單一真相源（SSoT）**，一處更新、處處正確                    |
| 進度全靠腦記       | 每個專案有「交接文件」，失憶的下一個 agent 直接接手                |
| 記憶外掛要上雲、綁廠商  | **純檔案、可在本機知識庫運作、零廠商綁定**                        |
| 知識亂堆         | 動態工作區與靜態知識倉庫分流，越用越乾淨                         |

**一句話價值主張：** 把你的 AI，從「每次都要重新教的實習生」，變成「上工前會先看交接文件的老手」。

---

## 它怎麼運作（30 秒看懂）

BrainStem 的核心是一個鐵律：**記憶的責任在「檔案 + 指令」，不在 AI。**

每個 AI 開場都是失憶的新人。BrainStem 給它三樣東西：

1. **一本它每次都會讀的書**（你的知識庫裡的幾個關鍵檔）。
2. **一張便利貼，叫它「上工先讀那本書」**（`AGENTS.md` — 一個被上萬個專案採用的開放標準）。
3. **一套交接規則**，讓任何 AI 做完都把進度寫回書裡，下一個無縫接手。

於是「記憶」不再依賴任何單一 AI 記得什麼——它一直躺在那本所有 AI 都讀得到的共讀之書裡。

---

## 架構分層（穩的歸穩、動的歸動）

```
┌─ kernel（幾月才變）   你是誰、怎麼合作、當前重心      ← AI 開場必讀
├─ 地圖（中速變）        有哪些專案、關鍵字怎麼觸發
├─ 動態狀態（每次變）    各專案做到哪、下一步、交接日誌    ← AI 接手用
└─ 知識倉庫（慢變）      沉澱下來的可重用知識
```

加上**兩條生命週期**：
- **會完成的 Project** → 動態工作台，套交接 / 回流工作流。
- **永不結束的情報流**（每日新聞、商機、選股、素材）→ 提示詞 → 收件匣 → 審核 → 沉澱或升級。

加上**跨工具接入層**：一份 `AGENTS.md` 同時餵 Chat、Cowork、Codex、自架 agent；重檢索交給你的工業級檢索引擎（如 GBrain），輕量接力留給日常對話。

---

## 安裝前準備（Requirements）

BrainStem 本身只是**檔案 + 約定**，不是要跑的服務，所以前置需求很輕：

- **一個 markdown 知識庫資料夾。** Obsidian Vault 最理想，但任何 markdown 資料夾都行——**Vault 不是必須**，BrainStem 不依賴 Obsidian 的任何外掛或功能。
- **一個能讀寫本機檔案的 AI agent。** 例如 Claude Cowork / Claude Code、Codex、Cursor，最好支援 `AGENTS.md`，或能開「掛載資料夾的 Project」。
- **（強烈建議）用 git 管你的知識庫**，這樣 append-only 交班與回流都有版本可回溯。

**不需要：** 伺服器、雲端帳號、資料庫、API key、向量庫。BrainStem 本身不上雲、不綁廠商；實際資料流取決於你選用的 AI agent / model provider。

**選配（都不是必須）：** 想要工業級檢索／合成可接 [GBrain](https://github.com/garrytan/gbrain) 這類引擎；想要跨 session 的 agent 個人化記憶可接 Mem0。沒有它們，BrainStem 的交班與治理照常運作。

---

## 30 秒安裝

1. 把這個 repo 解壓到你的知識庫（Obsidian Vault / 任何 markdown 資料夾）。
2. 對你的 AI agent 說：**「讀 `INSTALL.md`，幫我安裝 BrainStem。」**
3. agent 會問你幾個問題、鋪好資料夾、放好種子檔，然後告訴你下一步。

完整人類版步驟見 [`QUICKSTART.md`](QUICKSTART.md)。

---

## 適合誰

- 重度使用 AI、且**橫跨多個工具**（Chat / Cowork / Codex / 自架 agent）的人。
- 用 Obsidian / Notion / markdown 建第二大腦、希望 AI 能無縫接上的人。
- 重視**資料主權與隱私**、不想把記憶交給雲端外掛的人。
- 知識工作者、研究者、一人公司、builder。

## 不適合誰（誠實說）

- 只用單一 AI、單一對話、偶爾問問題的輕度使用者——你不需要這套。
- 期待「裝了就全自動、零維護」的人——BrainStem 用紀律換掌控，它不是魔法。

---

## 跟 GBrain / Mem0 是什麼關係（不是競品）

常有人問「這不就是 GBrain / Mem0 嗎？」——不是，它們在不同層、可以一起用：

> **BrainStem does not compete with GBrain or Mem0.** GBrain indexes and synthesizes your Vault (retrieval + synthesis engine). Mem0 can provide optional cross-session agent memory (facts layer). **BrainStem is the governance layer**: what agents must read, where they may write, what must stay append-only, and what requires human approval before entering the stable knowledge layer.

一句話：**Obsidian Vault 是地基／真相源；GBrain 是查詢與合成引擎；Mem0 是選配的 agent 記憶；BrainStem 是讓 agent 不亂讀、不亂寫、不污染穩定知識層的 SOP。** 引擎可換，治理那層不換。

> ⚠️ **搭配鐵則：** 任何會自動寫入的工具（GBrain 的 dream-cycle、scheduled 任務、Mem0）一律只寫進受管的收件／輸出區（如 `Z01-new/`、`gbrain-inbox/`、scheduled output）；要進 `wiki/`、domain folders、`about-me`、stable index 等穩定層，必須經 BrainStem 的人批准閘門。

---

## 這個 repo 裡有什麼

```
BrainStem/
├── README.md            ← 你正在讀
├── INSTALL.md           ← 給 AI agent 的安裝提示詞（核心）
├── QUICKSTART.md        ← 人類 5 分鐘上手
├── VERSION
├── CHANGELOG.md
├── templates/           ← 種子檔（agent 安裝時會用到）
│   ├── about-me.md
│   ├── AGENTS.md
│   ├── PROJECT-RADAR.md
│   ├── project-instructions.md
│   ├── _TEMPLATE-status.md
│   └── SCHEDULED-FLOW.md
├── LICENSE             ← MIT
└── docs/
    ├── ARCHITECTURE.md  ← 完整架構深入
    └── MENTAL-MODEL.md  ← 心智模型 + 五條彎路（教學用）
```

---

*BrainStem 站在開放標準（AGENTS.md，由 Agentic AI Foundation／Linux Foundation 託管）之上，不重造輪子。它賣的不是檔案，是把這套第一次就跑通的判斷。*
