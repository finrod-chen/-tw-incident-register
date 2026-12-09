# tw-incident-register

台灣上市櫃公司資安事件追蹤（附事實查核連結）。單檔靜態頁面，部署在 Cloudflare Pages：https://tw-incident-register.pages.dev

- 原始碼：`site/index.html`
- 部署：push 到 `main` 後由 GitHub Actions 執行 `wrangler pages deploy`（見 `.github/workflows/deploy.yml`）
- 需要在 repo 的 Settings → Secrets and variables → Actions 設定 `CLOUDFLARE_API_TOKEN`（權限：Cloudflare Pages: Edit）與 `CLOUDFLARE_ACCOUNT_ID`
