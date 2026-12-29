# 唐宋 · AI 互动网页作品展厅

这是一个专为 **Cloudflare Pages** 设计的零构建纯静态网页作品集仓库。所有公开发布的互动图鉴、可视化报告与学习手册均按独立子目录存放，推送到 `main` 分支后自动部署上线。

## 已上架作品

| 路径 | 作品名称 | 分类 | 说明 | 更新日期 |
| --- | --- | --- | --- | --- |
| [`/cthulhu/`](./cthulhu/) | 旧日密典 · 克苏鲁神话人物全图鉴 | 知识图鉴 | 18 位暗黑漫画风定制立绘（WebP 轻量版 4.7 MB）+ SAN 值互动 + 神系谱系 + 《根本没有这种副本》原著溯源与 17 部作品推荐 | 2026-12-29 |

## Cloudflare Pages 3 步绑定上线

1. 打开 Cloudflare 后台 → **Workers & Pages** → **Create** → **Pages** → **Import an existing Git repository**。
2. 选择本仓库：`akaososm-ui/tangsong-web-showcase`。
3. 填写构建配置后点击 **Save and Deploy**：
   - **Production branch**：`main`
   - **Framework preset**：`None`
   - **Build command**：留空
   - **Build output directory**：`/`

> **小提示**：上线后建议在项目的 **Custom domains** 里绑定你自己的二级域名（例如 `works.你的域名`），国内直连比默认 `.pages.dev` 稳定得多。

## 后续上架新作品流程

1. 新建作品子目录 `<slug>/`，放入 `index.html` 与压缩后的 WebP 图片（`images/*.webp`）。
2. 如需返回展厅首页，在作品顶栏加上 `<a href="../">← 作品展厅</a>`。
3. 在根目录 `works.json` 与 `index.html` 的 `WORKS` 数组中追加一条作品记录，并在 `_headers` 中按需补充缓存规则。
4. 执行 `git add . && git commit -m "feat: add <slug>" && git push`，Cloudflare Pages 会在数十秒内自动更新上线。
