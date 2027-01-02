# dogkun.dpdns.org

阿狗君（DOG KUN）的个人主页 + 日志 —— 风格基于《明日方舟：终末地》UI 语言。

- 在线地址：<https://dogkun.dpdns.org/>
- 主页：`index.html`（单文件，样式、字体、脚本全部内嵌，双击即可离线打开）
- 日志：<https://dogkun.dpdns.org/blog/>（Jekyll 自动把 `_posts/` 里的 Markdown 解析成页面）
- 旧版（2023）页面保留在 `legacy-2023` 分支

## 写一篇新日志

不需要装任何东西，在 GitHub 网页上就能写：

1. 进入 `_posts/` 文件夹 → **Add file → Create new file**
2. 文件名：`年-月-日-英文短名.md`，例如 `2027-01-05-first-video.md`
3. 内容照抄下面的模板，改完点 **Commit changes**，等 1 分钟左右刷新 `/blog/`

```markdown
---
title: "文章标题"
date: 2027-01-05 20:00:00 +0800
tags: [随笔, 建站]
summary: "在列表里显示的一句话简介。"
---

正文用 Markdown 写。
```

支持：`##` 标题、`**加粗**`、`*斜体*`、列表、`>` 引用、链接、图片、代码块（写明语言会有语法高亮）、表格、`---` 分隔线。
文件名请用英文和短横线（不要空格和中文）。

## 目录

| 路径 | 说明 |
| --- | --- |
| `index.html` | 主页（单文件，不经过 Jekyll 处理） |
| `_posts/` | 日志的 Markdown 源文件 |
| `blog/index.html` | 日志列表页（模板 `_layouts/blog.html`） |
| `_layouts/post.html` | 文章页模板 |
| `_includes/` | 顶栏、页脚、脚本片段 |
| `assets/site.css` | 站点样式（由 `index.html` 的内联样式 + 博客样式合并生成） |
| `_config.yml` | Jekyll 配置（永久链接 `/blog/:year/:month/:day/:title/`、时区） |
| `blog/feed.xml` | RSS 订阅源 |
| `CNAME` | 自定义域名 `dogkun.dpdns.org` |
