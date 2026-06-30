<div align="center">

# 📘 log_my_toeic_study
### 多益每日讀書足跡與進度自動化回報系統

*一個讓多益備考紀錄自動寫入 Google 試算表、並由 AI 教練即時給予回饋的 Hermes Agent Skill*

[![Skill](https://img.shields.io/badge/Agent-Hermes-6f42c1?style=flat-square)](#)
[![Status](https://img.shields.io/badge/status-active-success?style=flat-square)](#)
[![Trigger](https://img.shields.io/badge/語言-繁體中文-blue?style=flat-square)](#)
[![License](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)](#)

</div>

---

## ✨ 專案簡介

`log_my_toeic_study` 是一份結構化的 SOP 設計文件，用於引導 **Hermes Agent** 自動完成多益讀書紀錄的蒐集、寫入與回饋流程。

只要一句指令：

> 💬 「Seren，我要回報今天多益進度」

Agent 就會主動詢問、整理資料、寫入 Google Sheets，並以「多益檢定規劃導師」的身分給予溫暖的英文教練式鼓勵 — 全程不需手動操作試算表。

---

## 🧭 流程總覽

```mermaid
flowchart LR
    A["👋 使用者觸發指令"] --> B["🗣️ Agent 主動提問"]
    B --> C["🕒 自動加上時間戳記"]
    C --> D["📊 寫入 Google Sheets"]
    D --> E["💪 教練語氣回饋 + 倒數計時"]
```

---

## 🔑 觸發條件

| 項目 | 內容 |
|------|------|
| 技能名稱 | `log_my_toeic_study` |
| 觸發語句 | `Seren，我要回報今天多益進度` |
| 執行身分 | Hermes Agent → 多益檢定規劃導師 |

---

## 📋 標準作業流程 (SOP)

### 1️⃣ 主動引導互動
Agent 啟動後，會主動詢問兩個關鍵問題：

- 📚 **今天讀了什麼多益單元？**
  > 例如：背了 30 個單字、練習 20 題聽力 Part 1
- 📈 **今天的答對率或備考心得是什麼？**

### 2️⃣ 時間戳記與資料包裝
自動擷取系統當前日期，格式化為 `YYYY/MM/DD`，作為紀錄的時間基準。

### 3️⃣ 外部 API 工具調用（Google Sheets API）
Agent 會自動定位雲端硬碟中名為 **『多益學習進度表』** 的試算表，並將資料寫入下列三個欄位：

| 欄位 | 內容 | 來源 |
|:---:|------|------|
| **A** | 日期 | 系統自動抓取 |
| **B** | 讀書單元 | 使用者回答 (1) |
| **C** | 備考心得 | 使用者回答 (2) |

### 4️⃣ 倒數計時與情緒回饋
資料寫入成功後，Agent 切換為 **「多益檢定規劃導師」** 語氣：

- 💌 以英文老師的身分給予溫暖且專業的正面鼓勵
- ⏳ 自動計算距離 **2026 年 8 月 16 日多益官方考試** 的剩餘天數
- 🔥 提醒使用者維持「黃金 6 週衝刺節奏」

---

## 🛡️ 安全性宣告

> 本技能之 API Key 與 OAuth 2.0 憑證皆妥善保存於本機端環境變數
> (`~/AppData/Local/hermes/config.yaml`)
>
> 本開源腳本僅包含邏輯工作流程，**不涉及任何個人資安隱私憑證**。

---

<div align="center">

**🎯 持續紀錄，穩定進步，順利達標多益目標分數！**

</div>
