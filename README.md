# 后山随笔

Hugo 静态博客，部署在 GitHub Pages：https://houshanshushu.github.io/

- 文章在 `content/posts/`，一篇一个 Markdown 文件
- 构建产物在 `docs/`，Pages 从 main 分支的 `/docs` 目录发布
- 发布流程：`hugo --minify --destination docs` 后把 `docs/` 的变更推到 GitHub
- 本地预览：`hugo server -D`
