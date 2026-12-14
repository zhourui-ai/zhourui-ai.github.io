# ZHOU RUI · 个人作品集（Kimi 像素极客美学 × Vante 3D 螺旋丝带终极版）

100% 静态自托管（零外部 CDN 依赖、自带开源 `Fusion Pixel 12px Monospaced SC` 像素字体与本地 `Three.js 0.170`），国内打开秒加载，随时免费部署上线。

## 上线前只需改 1 处
打开 [`index.html`](./index.html)，搜索并把 `YOUR_GITHUB_USERNAME` 替换为你真实的 GitHub 用户名即可（共 2 处：`GITHUB_PROFILE` 常量与收官页链接）。

## 本地预览
```powershell
cd D:\java-120days\portfolio-kimi-vante
python -m http.server 8095
# 浏览器打开 http://localhost:8095
```

## 免费极速部署（三选一）
1. **腾讯云 EdgeOne Pages**（国内访问极速，Boss 直聘手机端秒开）：直接拖入本文件夹或绑定 GitHub 仓库，无需构建命令。
2. **Cloudflare Pages**：连接仓库，Build command 留空、Output directory 填 `.`，10 秒自带 HTTPS。
3. **GitHub Pages**：推送到 `<你的用户名>.github.io` 仓库根目录即可。
