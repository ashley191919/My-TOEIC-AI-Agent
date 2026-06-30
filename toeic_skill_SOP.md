<div align="center">

# 📘 log_my_toeic_study
### ⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯
*Autonomous TOEIC Progress Tracker for Hermes Agent*

<br>

![Banner](https://img.shields.io/badge/LOG_MY_TOEIC_STUDY-v1.2.0-blue?style=for-the-badge&logo=codeforces&logoColor=white)
![Status](https://img.shields.io/badge/Environment-Hermes_AI_Core-black?style=for-the-badge&logo=googlecloud&logoColor=white)

</div>

---

## ✦ System Overview
本系統旨在將「備考焦慮」轉化為「可視化數據」。透過與 Seren 的深度互動，每一份讀書足跡都將被精確地序列化至雲端資料庫，確保您的努力有跡可循。

<br>

## ✦ Execution Flow (SOP)
<div align="center">

| 階段 | 觸發動作 | 系統邏輯 |
| :--- | :--- | :--- |
| **01. Induction** | 語音/文字指令 | 初始化對話上下文 |
| **02. Extraction** | 雙向資訊交互 | 捕捉單元進度與備考心得 |
| **03. Serialization** | Google Sheets API | 格式化時間戳記並寫入遠端列 |
| **04. Motivation** | 導師反饋機制 | 考前倒數演算與激勵語音生成 |

</div>

<br>

## ✦ Security & Integrity
> 我們採取 **Zero-Credential Policy**，確保您的隱私密鑰與邏輯執行層完全分離。

*   **Config Isolation**: 所有 OAuth 2.0 憑證皆被隔離於本地 `~/AppData/Local/hermes/config.yaml`。
*   **Encrypted Pipeline**: 僅通過加密通道進行 Google Drive 資料寫入。

<br>

## ✦ Timeline Status
*距離 2026 年 8 月 16 日官方考試，剩餘：*
<div align="center">

```text
[||||||||||          ] 65% Completed
