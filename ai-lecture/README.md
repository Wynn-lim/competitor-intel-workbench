# AI 讲课工作台 · 静态部署版

本仓库仅存放 Vite 构建后的静态站点产物（`dist` 内容），用于 GitHub Pages 线上访问。
本地源码保留在工作目录，不随本仓库公开。

- 线上地址：https://wynn-lim.github.io/ai-lecture-workbench/
- 部署方式：push 到 `main` 分支后，GitHub Actions 自动构建并发布到 Pages（见 `.github/workflows/deploy.yml`）。
- 许可说明：交互结构基于 `luoluo-121/neural-creator-dashboard` 改造，原仓库为 PolyForm Noncommercial 1.0.0；本页面仅用于内部学习与非商业分享，商业使用需另行授权或替换素材与代码。

## 本地验证

```bash
npm install
npm run build
npm run preview
```
