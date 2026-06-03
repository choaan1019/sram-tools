# sram-tools

零件開發工程工具集（測試專案）

## 用途

測試與驗證 Claude Code 工作模式，作為後續工具開發的基礎框架。

## 主要檔案

| 檔案 | 說明 |
|------|------|
| `AGENTS.md` | 專案規則與工作模式設定 |
| `README.md` | 本說明文件 |

## 工作模式

- **開工**：告訴 Claude「開工」，它會讀 AGENTS.md 和 Obsidian 駕駛艙，檢查 Git 狀態並建議下一步
- **收工**：告訴 Claude「收工」，它會更新 Obsidian 駕駛艙並視需要 commit + push

## 部署

GitHub Pages：https://choaan1019.github.io/sram-tools/

## 安全原則

- API key、token、密碼不放入 repo
- Firebase 前端 config 可公開，Admin 憑證不可公開
- 資料只存座號與班級代號，不存真名
