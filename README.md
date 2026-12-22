# 阿轩AI出海 · 博客

Hugo 静态博客，PaperMod 主题，域名 474668.xyz。YouTube 频道「阿轩AI出海」的配套站点：视频的步骤、命令、链接整理成文字版文章。

## 本地预览

先装 Hugo（Mac 上一句搞定）：

```bash
brew install hugo
```

然后在博客目录里启动本地预览：

```bash
cd blog
hugo server
```

浏览器打开 http://localhost:1313/ 就能看效果，改文章会自动刷新。按 Ctrl+C 停止。

## 写新文章

在 `content/posts/` 里新建一个 `.md` 文件，文件名用英文小写加连字符（它会成为网址的一部分），比如 `content/posts/mac-ai-tools.md`。文件开头照这个格式写：

```markdown
---
title: "文章标题"
date: 2026-12-22
draft: false
tags: ["Mac", "AI工具"]
categories: ["Mac 软件"]
description: "一句话简介，会出现在首页列表和 Google 搜索结果里。"
---

正文从这里开始，Markdown 格式。
```

- `draft: true` 是草稿，本地预览能看到（加 `hugo server -D`），正式发布前改成 `false`。
- 代码块用三个反引号包起来，页面上会自动带复制按钮，方便读者复制命令。

## 部署到 Cloudflare Pages（还没做，步骤如下）

两种方式，选一种：

**方式一：连 Git 仓库（推荐，以后发文章自动上线）**

1. 把这个 `blog/` 目录推到 GitHub（新建一个仓库）。
2. 登录 Cloudflare 控制台 → Workers & Pages → Create → Pages → Connect to Git，选这个仓库。
3. 构建设置：Framework preset 选 Hugo；Build command 填 `hugo --minify`；Build output directory 填 `public`。
4. 环境变量里加一个 `HUGO_VERSION`，值填 `0.172.4`（和本地版本一致，避免构建差异）。
5. 部署成功后，在项目的 Custom domains 里添加 `474668.xyz`，按提示在域名 DNS 里加一条 CNAME 记录指向 Pages 给的地址（如果域名的 DNS 已经托管在 Cloudflare，会自动配好）。

**方式二：直接上传（不用 Git，手动）**

1. 本地运行 `hugo --minify`，生成 `public/` 目录。
2. Cloudflare 控制台 → Workers & Pages → Create → Pages → Upload assets，把 `public/` 整个文件夹拖上去。
3. 同样在 Custom domains 里绑 `474668.xyz` 并配 DNS。
4. 缺点：每次发新文章都要重新构建、重新上传。

绑好域名后，HTTPS 证书 Cloudflare 会自动签发，不用管。

## 目录结构

- `hugo.toml` — 站点配置（标题、菜单、主题参数）
- `content/posts/` — 文章
- `content/about.md` — 关于页面
- `themes/PaperMod/` — 主题
- `public/` — 构建产物（部署时上传的就是它，不要手动改）
