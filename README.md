# 珠宝店札记 (jewelryonsale)

基于 Quarto + GitHub Pages 的个人 coding / research 博客：https://zhubaodian1027.github.io

## 本地预览

```bash
quarto preview
```

## 日常写文章与发布

1. 在 `posts/` 下新建目录 `YYYY-MM-DD-slug/index.qmd`（也可以直接放 `.ipynb` Notebook）。
2. 如文章包含需要执行代码的 `{python}` 块，先本地运行一次 `quarto render` 生成 `_freeze/` 缓存。
3. 提交并推送到 `main`，GitHub Actions 会自动构建并发布到 `gh-pages`：
   ```bash
   git add .
   git commit -m "post: xxx"
   git push
   ```

## 开启 Giscus 评论区

仓库已开启 Discussions：
1. 访问 [giscus.app](https://giscus.app/) 为 `zhubaodian1027/zhubaodian1027.github.io` 安装 Giscus App。
2. 取消 `_quarto.yml` 中 `comments.giscus` 的注释并 `git push` 即可生效。
