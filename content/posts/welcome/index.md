---
title: "博客搭建记录：Hugo + DoIt + GitHub Pages"
subtitle: ""
slug: "hugo-doit-github-pages"
date: 2026-06-27T00:00:00+08:00
lastmod: 2026-06-27T00:00:00+08:00
draft: false
authors: ["Wenhlee"]
description: "使用 Hugo DoIt 主题搭建个人 GitHub 博客的第一篇记录。"
tags: ["Hugo", "DoIt", "GitHub Pages"]
categories: ["博客"]
series: ["站点建设"]
featuredImage: ""
featuredImagePreview: ""
toc:
  enable: true
math:
  enable: false
lightgallery: true
license: ""
---

这是博客的第一篇文章，也是一份搭建记录。

<!--more-->

## 技术选型

这个站点使用 [Hugo](https://gohugo.io/) 生成静态页面，主题选择 [DoIt](https://github.com/HEIGE-PCloud/DoIt)。DoIt 适合技术博客：它内置了目录、搜索、深色模式、标签分类、代码高亮和 RSS。

## 当前功能

- 中文站点配置
- 首页个人简介
- 文章、分类、标签和关于页面
- Fuse 本地搜索
- 代码高亮和文章目录
- GitHub Pages 自动部署

## 写作方式

新文章可以放在 `content/posts/` 目录。推荐使用页面包结构，方便给每篇文章放配图：

```text
content/posts/my-post/
  index.md
  cover.png
```

本地安装 Hugo extended 后，可以运行：

```bash
hugo server -D
```

发布时把代码推送到 GitHub，GitHub Actions 会自动构建并部署到 Pages。
