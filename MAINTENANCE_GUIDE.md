# Value Compass Research 网站维护指南

这份指南面向第一次参与网站维护的成员，说明如何在不直接修改线上网站的情况下，安全地更新论文、博客和资源页面。

## 1. 网站内容在哪里

- `_posts/`：论文页面，一篇论文对应一个 Markdown 文件。
- `_talks/`：Blog/Talk 页面。
- `_resources/`：Related Works/Resources 页面。
- `_pages/`：论文列表等固定页面。
- `_layouts/`、`_includes/`：页面模板和公共组件。
- `images/`：论文、博客和页面使用的图片。
- `_config.yml`：Jekyll 网站配置。

## 2. 每次修改前

先进入 Research 仓库，并确保 `main` 分支是最新的：

```powershell
git switch main
git pull --ff-only
```

然后创建一个只用于本次修改的新分支：

```powershell
git switch -c update/简短的修改名称
```

例如：

```powershell
git switch -c update/add-new-paper
```

不要直接在 `main` 分支修改内容。

## 3. 本地预览

第一次运行时安装依赖：

```powershell
bundle install
```

启动本地网站：

```powershell
bundle exec jekyll serve
```

浏览器访问：

```text
http://127.0.0.1:4000/Research/
http://127.0.0.1:4000/Research/papers/
```

修改并保存 Markdown 文件后，Jekyll 会自动重新构建页面；刷新浏览器即可看到结果。

## 4. 新增论文

在 `_posts/` 中新建 Markdown 文件，文件名建议使用：

```text
YYYY-MM-DD-paper-title.md
```

可以复制一篇已有论文作为模板，再修改标题、作者、日期、链接、图片和标签。基本结构如下：

```yaml
---
layout: post
title: Paper Title
authors: Author One, Author Two
paper_url: https://arxiv.org/abs/xxxx.xxxxx
date: 2026-01-01 00:00:00
image: images/posts/example/detail.png
coverImage: images/posts/example/cover.png
tags: Alignment Evaluation
permalink: /paper-short-name
---
```

提交前请检查：

- 标题、作者、日期和论文链接是否正确。
- 图片路径及文件名大小写是否一致。
- `permalink` 是否与已有页面重复。
- 本地论文列表和论文详情页是否都能正常打开。
- 页面在常用桌面宽度和手机宽度下是否可读。

## 5. 提交修改

先查看修改范围：

```powershell
git status
git diff
```

只添加本次修改的文件：

```powershell
git add 文件路径
```

创建一次提交：

```powershell
git commit -m "add new paper"
```

将分支推送到 GitHub：

```powershell
git push -u origin 当前分支名
```

## 6. 创建 Pull Request

在 GitHub 中创建 Pull Request（PR），目标分支选择 `main`。PR 描述应说明：

- 修改了什么。
- 为什么修改。
- 本地检查了哪些页面。
- 是否增加了图片或其他文件。

PR 经过检查并合并后，再根据仓库当前的 GitHub Pages 配置确认线上页面是否更新。

## 7. 出现问题时

- 不确定修改了哪些文件：运行 `git status`。
- 想看具体改动：运行 `git diff`。
- 本地页面没有变化：查看运行 Jekyll 的窗口是否报错，然后刷新浏览器。
- 线上没有立即变化：先查看 GitHub Actions/Pages 的构建状态，并等待部署完成。
- 不确定能否提交：先保留在个人分支中，不要合并到 `main`。
