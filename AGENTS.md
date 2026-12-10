# 珠宝店札记 (jewelryonsale) — Agent 仓库约定

本仓库是 Quarto 个人博客 **珠宝店札记**（英文名：`jewelryonsale`，线上地址：`https://zhubaodian1027.github.io/`，GitHub 仓库：`zhubaodian1027/zhubaodian1027.github.io`）。

## 发新文章标准流程

当用户要求发布新文章、把某份笔记/Notebook 发到博客、或把对话整理成博客时，按以下流程执行：

1. **创建文章目录**：在 `posts/` 下新建 `YYYY-MM-DD-<kebab-case-english-slug>/`（日期默认取当天，slug 用简洁英文短语）。
2. **写入内容**：
   - Markdown / Quarto 写作生成 `index.qmd`；若源材料是 Jupyter Notebook（`.ipynb`），复制进去并确保首个 Markdown cell 包含完整 YAML frontmatter。
   - 必需 frontmatter 字段：`title`、`description`（1–2 句精炼摘要，用于首页卡片与社交预览）、`date`（`YYYY-MM-DD`）、`categories`（优先复用：`research`, `coding`, `systems`, `papers`, `experiments`, `tools`, `notes`）。
   - 如果文章引用论文，顺手把 `.bib` 放同目录并在 frontmatter 加 `bibliography: references.bib`。
   - 图片等静态资源放同目录并使用相对路径引用。
3. **本地渲染验证（强制）**：
   - 运行 `quarto render`，确认退出码为 0 且无致命警告；
   - 若文章包含可执行代码块（如 `{python}`），确保生成的 `_freeze/` 缓存一并提交。
4. **预览或发布**：
   - 若用户明确说「先预览 / 先看一眼 / 别推」，不要 push，提示运行 `quarto preview` 或汇报本地预览状态；
   - 否则执行 `git add . && git commit -m "post: <简短标题>" && git push`，并检查 GitHub Actions（`Publish Quarto Blog`）与 Pages 部署状态。
5. **汇报结果**：给出新文章的线上完整 URL：`https://zhubaodian1027.github.io/posts/<目录名>/`。

## 不要破坏的约束

- 不要把 `_site/` 或 `.quarto/` 提交进 Git；**必须保留 `_freeze/` 在 Git 中**。
- 修改主题优先改 `theme-light.scss`、`theme-dark.scss`、`styles.css`，不要把无关 Markdown 放到 `posts/` 外被误渲染。
