# Changelog

## 2026-12-25 — 管理密钥重置

- 忘记管理密钥，重置 Cloudflare Worker（api.aiduty.asia / analytics）KV `token_hash` 为新密钥的 `sha256(salt + 新密钥)`。
- 同步更新页面 `AUTH.hash` 离线回退哈希（`ef9b87835c133308855277a7.html`）。

## 2026-12-25 — 相对路径化，子路径 / 自定义域均可运行

- `ef9b87835c133308855277a7.html`：manifest / 图标 / service worker 注册从根绝对路径（`/manifest.json`、`/icons/...`、`/sw.js`）改为相对路径，页面在 `/ops-9f4k2z/` 子路径下也能加载 PWA 资源。
- `manifest.json`：`start_url` / `scope` / `icons` 改相对路径（`./`）。
- `sw.js`：`CORE_ASSETS` 与离线回退改相对路径，`CACHE_VERSION` → `admin-v2`。
- 新增 `index.html`：跳转到 `ef9b87835c133308855277a7.html`（`/ops-9f4k2z/` 与未来根域 `/` 可直接进入）。
- 删除 `.github/workflows/pages.yml`：所属 Pages 已改为「从分支部署（legacy）」，该工作流每次 push 都会失败（`configure-pages` 无权限 + `cp admin.html` 引用了仓库不存在的文件）。
- 说明：`aiduty.asia` 404 的根因是仓库 Pages 设置里 **没有绑定自定义域**（API `cname: null`），需要在 GitHub 仓库 Settings → Pages 填 `aiduty.asia`（并在账户 Settings → Pages 完成域名 TXT 验证）。
