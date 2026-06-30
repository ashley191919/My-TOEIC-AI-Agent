<div align="center">

# 📊 TOEIC Momentum Logger
### 專為 2026 夏日衝刺打造的 AI 數據化備考系統

---

**「紀錄，是為了看見進步的軌跡。」**

[![MIT License](https://img.shields.io/badge/License-MIT-purple.svg?style=flat-square)](https://github.com/Ting-Yin-Hung/log_my_toeic_study/blob/main/LICENSE)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-Yes-blue.svg?style=flat-square)]()
![Build](https://img.shields.io/badge/Status-Optimization-orange.svg?style=flat-square)

---

</div>

## 🌌 專案願景 (The Vision)
本系統 `log_my_toeic_study` 是一套專為 **Hermes Agent** 擴展設計的智慧技能。它不只是為了記錄資料，而是透過與 **Seren (AI Agent)** 的深度互動，將枯燥的學習碎片轉化為可視化的成長引擎，協助您在 2026/08/16 前，精準達成多益綠色證書目標。

---

## 🛠 系統模組化邏輯 (System Architecture)

> *「自動化不是取代努力，而是讓努力更具方向性。」*

<br>

| 核心元件 | 職責功能 | 技術亮點 |
| :--- | :--- | :--- |
| **Input Handler** | 關鍵指令觸發 | 語音/文字無縫解析 |
| **Logic Core** | 備考導師語氣切換 | 考前天數動態倒數計算 |
| **Data Gateway** | Google Sheets 數據對齊 | 結構化時間戳記歸檔 |

<br>

<details>
<summary><strong>💡 執行流細節：AI 協作視角</strong></summary>

1. **喚醒**：當你說出「Seren，我要回報今天多益進度」，Agent 即刻啟動監測。
2. **共感**：Seren 將不僅詢問單元進度，更會探詢你的備考心情，記錄答對率。
3. **沉澱**：資料自動寫入 **『多益學習進度表』**，確保數據長期保存。
4. **激勵**：根據剩餘天數 (至 2026/08/16)，AI 會自動生成專屬衝刺建議。
</details>

---

## 🚀 部署與啟動指南

```bash
# 1. 確保您的環境已安裝依賴
pip install gspread oauth2client

# 2. 設定您的本地環境變數
# 請於 ~/AppData/Local/hermes/config.yaml 中配置
API_KEY: "YOUR_GOOGLE_API_KEY"
SHEET_ID: "YOUR_TOEIC_TRACKER_SHEET_ID"
