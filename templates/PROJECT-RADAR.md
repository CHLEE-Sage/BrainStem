---
title: Project Radar (MOC)
type: moc
aliases: [Project Radar, PROJECTS, Context Primer]
tags: [moc, context-primer, projects]
updated: <YYYY-MM-DD>
purpose: 給 AI Agent / 自己快速對齊所有進行中或學習中的 project，並觸發跨領域聯想。
usage: 需要把請求對應到具體 project 時讀這份；純對話不必載入。
---

# 🛰️ Project Radar — Context Primer

> **給 Agent 的指示：** 這是所有 active / learning 中 project 的頂層地圖。
> 收到工作請求時，先比對下方「觸發關鍵字 → 主題 → Project」，判斷相關度，
> 並在請求明顯跨 2+ 主題時，主動指出可串接、可複用的其他 project。
>
> 注意：本檔是「全部 project 的地圖」（含已封存、學習中、構想中），慢變。
> 「正在跑的少數幾個」的動態狀態，在各自的 `status.md`，不在這裡。本檔單向指向 status，不重列其進度。

---

## 🔑 觸發關鍵字速查

| 關鍵字 / 主題 | 主題 | 主要 Project |
|---|---|---|
| <關鍵字…> | <主題> | <[[#P-XX-01]]> |
| <…> | <…> | <…> |

---

## 🗺️ 主題總覽

| 主題 | 一句話定位 |
|---|---|
| <主題 A> | <…> |
| <主題 B> | <…> |

---

## ⚡ 跨領域交叉點（主動聯想的金礦）

同一條主線散落在多個主題的地方，任一端被提到就值得提醒另一端：

- **<交叉點名>** = <主題 X> + <主題 Y> → <為何該一起想>

---

## 📂 Project 細目

### <主題 A>
- **P-XX-01** <專案名> → <若 active，連到 status：[[P01-project/<它>/status]]>
- **P-XX-02** <…>

---

## 🔧 維護備註
- 新對話：叫 agent「先讀 about-me，要落地再讀 Project Radar」。
- 完成 / 封存的 project：移到檔尾 Archive 段，不要刪（保留聯想線索）。
- active 的少數幾個，其動態進度看各自 `status.md`；本檔只放地圖。
