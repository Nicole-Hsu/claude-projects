# KPI 填報系統 — 專案設定（給 AI agent 讀）

> 本檔宣告本專案的共用 cockpit，讓 Claude / Codex / Antigravity 三個 agent 都寫同一份工作筆記。

## 工作筆記(cockpit): 工作筆記_KPI.md

- **Obsidian vault**：`D:\我的雲端硬碟\Obsidian_第二大腦\claude專案\`
- **本專案 cockpit**：`工作筆記_KPI.md`（開工讀它、收工寫它，三個 agent 一致）

## 專案簡介
- 健康暨高齡照顧研發中心 KPI 填報系統。
- 前端 `index.html` + 後端 Google Apps Script（`Code.gs`）+ Google Sheets。
- ⚠️ **正確入口（GAS URL）**：`https://script.google.com/a/macros/mail.cgust.edu.tw/s/AKfycbzqeyMKZQSsQbFKfGPnfpHcpPoTkaEOljR7yOQ9WmLICrd05l10P6BpMtL_kr8QgSa4/exec`；頁面密碼 `3500`。
- ❌ GitHub Pages（`nicole-hsu.github.io/claude-projects/KPI/`）**無法使用**：頁面靠 `google.script.run` 與後端溝通，只有在 GAS 環境才有效，直接開 GitHub Pages 會噴 `google is not defined`。
- 隸屬 GitHub repo：claude-projects（本資料夾為其子目錄 `KPI/`）。

## 規矩
- 進度只寫進 cockpit `工作筆記_KPI.md`，不要再混進共用的 `工作筆記.md`。
- 改 `index.html` 後要部署 GAS 新版本才會生效。
