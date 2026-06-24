# SCHEDULED-FLOW — 情報流（B 類）生命週期

> BrainStem 有兩種東西，生命週期不同，別混為一談：
> - **A 類 Project**：會完成、要推進到目標 → 用 `status.md` 工作流（見 project-instructions）。
> - **B 類 Scheduled**：永不結束、週期性產出情報 → 走這條河。

## 一條河，四個位置

```
[1] 提示詞定義   → <情報流資料夾>/        每個 scheduled work 一個檔（排程/領域/輸出去向/提示詞）
       ↓ 執行
[2] 每次成品     → <收件匣>/              跑完的 deliverable 落這，待你審核
       ↓ 你人工審核「有用 or 太遙遠」
[3a] 有用可重用  → 回流對應主題 folder（過人工閘門）
[3b] 沒用        → 丟棄 / 留收件匣自然淘汰
       ↓ 若需持續追蹤
[4] 升級成 A 類  → <PROJECT層>/<它>/      變成一條線，套 status 工作流
```

規則：
- 收件匣是**中游不是倉庫**，東西在這等裁決，不久留。
- scheduled deliverable **預設不直接進主題 folder**，先過收件匣審核。
- B 類唯一通往 A 類的接口：第 4 步「需要持續追蹤」→ 升級。

## scheduled work 提示詞檔模板

放進 `<情報流資料夾>/`，一個任務一個檔：

```yaml
---
title: <任務名>
type: scheduled-task
schedule: <頻率，例 daily / weekly>
domain: <對應主題>
input: <資料來源/搜尋範圍>
output_folder: <收件匣路徑>
status: active
last_run:
next_run:
tags:
  - scheduled-task
  - agent
---

# <任務名>

## 提示詞（agent 每次執行讀這段）
<你要 agent 每次做的事：去哪找、找什麼、怎麼篩、產出什麼格式。
這段是任務本體，你要 review / 迭代的就是它。>

## 輸出規則
- deliverable 落到收件匣，檔名帶日期。
- 給高權重的幾條 + 為什麼 + 對我的下一步建議。
- 不要直接寫進主題 folder（等我審核）。
```
