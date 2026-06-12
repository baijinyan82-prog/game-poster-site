# GAME POSTER · 游戏海报艺术画廊

一个将经典游戏画面策展为高品质艺术纸印刷藏品的**纯静态**首页。

## 特性

- 🖼 馆藏陈列 / 分类索引 / 灯箱细赏的画廊式布局
- 🌐 7 国语言（简中 / 繁中 / 英 / 法 / 西 / 葡 / 日）
- ✨ 动态效果：Hero 3D 展台自动巡展、漂浮金尘、阅读进度条、导航滚动凝练、鼠标视差
- ⚡ 图片独立托管 + 懒加载，首页 HTML 仅约 140 KB
- 🔍 完整 SEO / Open Graph / Twitter Card / favicon
- ♿ 全程尊重 `prefers-reduced-motion` 无障碍偏好

## 目录结构

```
.
├── index.html          # 全部页面与逻辑（单文件）
└── assets/
    ├── favicon.svg
    └── img/            # 33 张海报图片
```

## 本地预览

直接用浏览器打开 `index.html` 即可，无需服务器。

## 部署

纯静态站点，可发布到任意静态托管（GitHub Pages / Cloudflare Pages 等）。

> 部署后请将 `index.html` 中 `<head>` 内 3 处 `https://example.com` 占位替换为真实域名，
> 以保证 Open Graph 分享图、canonical 链接正确。
