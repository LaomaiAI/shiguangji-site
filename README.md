# 拾光集 · AI 视觉作品集与提示词档案

「拾光集」是一份 AI 视觉作品与提示词档案，纯静态站点，无需构建、无需后端，双击 `index.html` 即可在浏览器中打开。

## 目录结构

```
index.html            单页站点（全部样式与交互内联）
works-data.js         作品与提示词数据（672 个媒体条目）
assets/hero-wide.jpg  首屏主视觉
assets/images/        535 张作品图（JPEG，含视频封面图）
assets/videos/        137 个作品视频（MP4，最大单文件约 10.9 MB）
```

## 本地查看

```bash
git clone https://github.com/LaomaiAI/shiguangji-site.git
cd shiguangji-site
open index.html        # macOS；Windows 直接双击 index.html
```

> 也可以起一个本地静态服务：`python3 -m http.server 8000`，然后访问 http://localhost:8000

## 说明

- 仓库体积约 357 MB，全部媒体已随仓库提交，clone 后即为完整可运行版本。
- 所有文件均小于 GitHub 的 100 MB 单文件上限，未使用 Git LFS。
