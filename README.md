# 駭了沒（tw-incident-register）

台灣上市櫃公司資安事件追蹤（附事實查核連結）。單檔靜態頁面，部署在 Cloudflare Pages：https://it-threats.sryze.cc

- 原始碼：`index.html`（repo 根目錄）
- 部署：Cloudflare Pages 已連結此 repo，push 到 `main` 會自動部署（不需 build 指令，輸出目錄留空）
- 聯絡信箱：contact@it-threats.sryze.cc

## 資料格式

資料獨立放在 `data.json`，頁面載入時 fetch。更新資料只需改這個檔，不必動 `index.html`。

```json
{ "updated": "2026-12-09",
  "rows": [ { "d": "12/06", "c": "2891", "n": "公司名", "s": "摘要", "st": "狀態",
              "k": "r", "v": [ { "l": "iThome", "u": "https://…" } ], "note": "查核備註（選填）" } ] }
```

- `k`：`r` 公司／子公司系統事件、`o` 委外平台／供應鏈、`b` 疑似／待釐清、`u` 暗網宣稱（未證實）
- `rows` 依日期由新到舊排列；非上市櫃對象的 `c` 填 `—`
