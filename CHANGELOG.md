# Changelog

## 2026-12-25 — 修复访问统计不上报（CORS 预检缺 Allow-Credentials）

- 根因：`script.js` 用 `navigator.sendBeacon(url, Blob(application/json))` 上报，Chromium 对 beacon 按 `credentials: include` 发请求 → 触发 CORS 预检，而 Cloudflare Worker `analytics` 的 `corsHeaders()` 没回 `Access-Control-Allow-Credentials: true` → 预检被浏览器拦下，POST 根本发不出去（12-21 之后全部访问无记录；手机 Safari 不受影响所以此前还有数据）。
- 修：Worker `analytics`（api.aiduty.asia）`corsHeaders()` 加 `Access-Control-Allow-Credentials: true`（已部署，绑定 KV/TOKEN_HASH、compatibility_date 2026-08-20 保持不变）。
- 验证：预检响应含 `access-control-allow-credentials: true`；单位机 Edge 打开 https://xn--yet060e.com/ 后 KV `d:2026-12-25` 1→2、`recent` 新增 19:10 桌面端记录。
- 另：页面 `AUTH.hash` 离线回退哈希改回与 KV `token_hash` 一致（8b8c82d9…，用户已把密码改回原来的）。

## 2026-12-25 — 管理密钥重置

- 忘记管理密钥，重置 Cloudflare Worker（api.aiduty.asia / analytics）KV `token_hash` 为新密钥的 `sha256(salt + 新密钥)`。
- 同步更新页面 `AUTH.hash` 离线回退哈希（`ef9b87835c133308855277a7.html`）。

- 另：`ef9b87835c133308855277a7.html` 数据概览「最近访客」改为与「访客记录」同源（`backendData.visitors`，按 IP 聚合、按最近访问倒序取前 10），列改为 时间/IP/来源/次数/设备/地区；此前取 `recent` 逐条访问事件会导致同一 IP 多行、与访客记录不一致。

- `sw.js` 改页面导航为 network-first（仍保留离线缓存回退），版本 admin-v2 → admin-v4；时间列统一用 `toLocaleString('zh-CN')`。

## 2026-12-25 — 相对路径化，子路径 / 自定义域均可运行

- `ef9b87835c133308855277a7.html`：manifest / 图标 / service worker 注册从根绝对路径（`/manifest.json`、`/icons/...`、`/sw.js`）改为相对路径，页面在 `/ops-9f4k2z/` 子路径下也能加载 PWA 资源。
- `manifest.json`：`start_url` / `scope` / `icons` 改相对路径（`./`）。
- `sw.js`：`CORE_ASSETS` 与离线回退改相对路径，`CACHE_VERSION` → `admin-v2`。
- 新增 `index.html`：跳转到 `ef9b87835c133308855277a7.html`（`/ops-9f4k2z/` 与未来根域 `/` 可直接进入）。
- 删除 `.github/workflows/pages.yml`：所属 Pages 已改为「从分支部署（legacy）」，该工作流每次 push 都会失败（`configure-pages` 无权限 + `cp admin.html` 引用了仓库不存在的文件）。
- 说明：`aiduty.asia` 404 的根因是仓库 Pages 设置里 **没有绑定自定义域**（API `cname: null`），需要在 GitHub 仓库 Settings → Pages 填 `aiduty.asia`（并在账户 Settings → Pages 完成域名 TXT 验证）。
