# KPI 填報系統 — 交接檔

## ⏯️ 目前做到哪
密碼欄 IME 組字問題修復完成並推上 GitHub（master + gh-pages）。

## 🚦 目前狀態
✅ 可正常運行。  
- 短網址 `nicole-hsu.github.io/claude-projects/KPI/` 可用（GitHub Pages）
- 後端 GAS 以 GET API 模式運作（同一 script，接受 `?fn=` 參數）
- 密碼欄三層修正均已部署：autofocus、全形轉半形、IME isComposing 保護

## ➡️ 下一步
1. 請那位使用者確認直接打 3500 是否已可登入（驗收本次修復）
2. 若仍有問題，請使用者提供瀏覽器名稱與版本，進一步排查

## ⚠️ 注意事項
- **GitHub Pages 分支**：程式碼在 `master`，但 GitHub Pages 服務 `gh-pages` 分支；每次改 `index.html` 都要 push 兩個分支（master 普通 push，gh-pages 需 `--force`）
- **GAS 部署**：`Code.gs` 修改後要在 GAS 上手動部署新版本才生效（`index.html` 改動不需重部署）
- **GAS URL**：`https://script.google.com/macros/s/AKfycbzqeyMKZQSsQbFKfGPnfpHcpPoTkaEOljR7yOQ9WmLICrd05l10P6BpMtL_kr8QgSa4/exec`（部署為「任何人」可存取）
- IME 問題根因：中文輸入法組字按 Enter，`keydown` 在文字寫入欄位前觸發，導致密碼比對失敗並清空欄位

## 🕐 最後更新
2026-12-08 · Claude Sonnet 4.6 @ DESKTOP-2830O63 · ✅ 已推（master 3692c8d）
