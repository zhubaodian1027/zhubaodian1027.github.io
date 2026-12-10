---
name: myblog
description: 一键将笔记、Markdown、Jupyter Notebook 或对话内容整理并发布到「珠宝店札记 (jewelryonsale)」Quarto 博客（/Users/newshal/T3/blog -> https://zhubaodian1027.github.io/）。当用户说「发到博客」「myblog」「发一篇博客」「把这篇笔记/Notebook 发到珠宝店札记 / jewelryonsale」「整理成博客发了」「更新博客」时触发。
---

# 珠宝店札记 (jewelryonsale) 一键发帖 Skill

无论当前工作目录在哪里，本 Skill 负责将指定材料整理、校验并发布到博客仓库 `/Users/newshal/T3/blog`。

## 固定配置

- **博客名**：珠宝店札记（英文名：`jewelryonsale`）
- **博客根目录**：`/Users/newshal/T3/blog`
- **文章目录**：`/Users/newshal/T3/blog/posts/YYYY-MM-DD-<english-slug>/`
- **线上基地址**：`https://zhubaodian1027.github.io/`
- **GitHub 仓库**：`zhubaodian1027/zhubaodian1027.github.io`
- **常用标签池**：`research`, `coding`, `papers`, `systems`, `experiments`, `tools`, `notes`（可按主题增补 1–2 个简洁英文标签）

## 执行步骤

### 1. 确定素材与模式
- **已有文件（`.md` / `.qmd` / `.ipynb`）**：读取源文件，同时把文中引用的本地图片一并复制到新文章目录并修正为相对路径。
- **对话/口述内容**：整理为结构清晰的技术/研究文章（少废话，善用公式、代码块、Callout、Mermaid 图与侧边批注 `.column-margin`）。
- **判断发布模式**：
  - 若用户说「先预览」「先看看」「别推」「草稿」→ **仅本地渲染/草稿模式**（若用户说草稿，在 frontmatter 加 `draft: true`），不执行 `git push`。
  - 否则默认 → **渲染验证通过后直接 commit & push 上线**。

### 2. 创建文章目录与 Frontmatter
创建 `/Users/newshal/T3/blog/posts/YYYY-MM-DD-<slug>/index.qmd`（若源为 `.ipynb` 则放 `index.ipynb`）：

```yaml
---
title: "文章标题"
description: "一到两句精准摘要，展示在首页列表和社交分享卡片中。"
date: "YYYY-MM-DD"
categories: [research, coding]
---
```

（若含参考文献，创建同目录 `references.bib` 并加 `bibliography: references.bib`。）

### 3. 本地构建校验（必须执行）
在 `/Users/newshal/T3/blog` 中运行：

```bash
quarto render
```

- 必须确认退出码为 0。
- 若有报错（如 YAML 语法、公式/图片路径缺失、代码执行失败），先修复再重跑。
- 若包含可执行代码产生了 `_freeze/` 改动，保留并一起提交（切勿删除 `_freeze/`）。

### 4. 提交与上线（非预览模式）
在 `/Users/newshal/T3/blog` 中执行：

```bash
git add .
git commit -m "post: <文章标题或简短主题>"
git push
```

推送后用 `gh run list --repo zhubaodian1027/zhubaodian1027.github.io --workflow "Publish Quarto Blog" --limit 1` 确认工作流已触发。

### 5. 回复用户
简洁回报：
- 本地文章路径（可点击绝对路径）
- 是否已 push 上线
- 文章线上访问地址：`https://zhubaodian1027.github.io/posts/YYYY-MM-DD-<slug>/`
