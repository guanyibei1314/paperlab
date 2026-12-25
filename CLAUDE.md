# paperlab

- `site/` 是构建产物，但要提交。改 `src/` 后运行 `npm run build`，不要手改 `site/`。
- 推送到 main 且改动了 `site/`，会自动发布到 GitHub Pages。任何分支的推送还会触发 Cloudflare Workers 构建。推送 main 之前先问我。
- `servetest.mjs` 和 `filetest.mjs` 的截图路径写死成了旧会话的临时目录，`playwright` 也不在 `package.json` 里。用之前先改这两处。
