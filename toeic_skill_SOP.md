<h1 align="center">
  <img src="https://raw.githubusercontent.com/MartinHeinz/MartinHeinz/master/wave.gif" width="30px">
  Log My TOEIC Study
</h1>

<p align="center">
  <strong>多益每日讀書足跡與進度自動化回報系統 | Hermes AI Agent Skill</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge" alt="Status">
  <img src="https://img.shields.io/badge/Language-Python-blue?style=for-the-badge&logo=python" alt="Language">
  <img src="https://img.shields.io/badge/Platform-Google_Sheets-4caf50?style=for-the-badge&logo=google-sheets" alt="Google Sheets">
</p>

<hr/>

## 🎯 系統目標 (Core Objective)

<p align="center">
  「透過 AI 減輕備考負擔，將瑣碎的紀錄過程轉化為結構化的成長數據。」
</p>

本技能為專屬 **Hermes Agent** 設計的自動化工作流，透過與 AI 助理 Seren 的對話，實現「多益進度秒速上雲」，並結合考前倒數機制，為 2026 年 8 月 16 日的官方考試提供黃金六週衝刺支援。

---

## 🛠 核心作業流程 (Standard Operating Procedure)

<details open>
  <summary>🔍 <strong>點擊查看自動化執行邏輯</strong></summary>
  <br/>
  
  | 步驟 | 動作 | 執行內容 |
  | :--- | :--- | :--- |
  | **1. 啟動** | 觸發指令 | 輸入 `「Seren，我要回報今天多益進度」` |
  | **2. 互動** | AI 引導 | Agent 詢問讀書單元與備考心得 |
  | **3. 存儲** | API 寫入 | 自動填入日期、單元與心得至「多益學習進度表」 |
  | **4. 回饋** | 激勵機制 | AI 老師給予專業鼓勵並顯示剩餘考前天數 |
</details>

---

## 🛡 安全性宣告 (Security & Privacy)

<p align="center">
  <img src="https://img.shields.io/badge/Security-Local_Config-yellow?style=for-the-badge&logo=shield" alt="Security">
</p>

*   **環境分離**：本開源腳本僅包含邏輯工作流程，**不包含**任何個人資安隱私憑證。
*   **本地管控**：所有 API Key 與 OAuth 2.0 憑證均受控於您的本地環境：
    *   `~/AppData/Local/hermes/config.yaml`

---

## 💡 快速部署指南

1. **環境配置**：確保 `Hermes Agent` 已安裝並正確連接至 Google API 控制台。
2. **表單準備**：在 Google Drive 建立 `『多益學習進度表』`，並開放 Agent 存取權限。
3. **部署**：將 `log_my_toeic_study` 技能檔案放入您的 Agent 技能路徑目錄中。
4. **啟動**：重啟 Agent 並隨時喚醒您的多益導師！

---

<p align="center">
  <em>“Efficiency in tracking, excellence in scoring.”</em>
</p>

<p align="center">
  <img src="https://komarev.com/github-vsc/index.svg?color=ff69b4&label=此技能被觸發次數&style=flat-square" alt="訪問量">
</p>
