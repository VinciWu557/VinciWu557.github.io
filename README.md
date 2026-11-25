# VinciWu557.github.io

个人博客。Hexo 源码在这个分支（`main`），渲染好的静态文件发布在 `gh-pages` 分支，GitHub Pages 从 `gh-pages` 提供服务：https://VinciWu557.github.io/

## 依赖

```bash
npm install
```

## 写文章

```bash
npx hexo new post "文章标题"    # 生成 source/_posts/文章标题.md
npx hexo server                  # 本地预览 http://localhost:4000
```

## 发布

```bash
npx hexo generate                # 渲染到 public/（已 gitignore）
npx hexo deploy                  # 把 public/ 推到 gh-pages
```

`npx hexo deploy --generate` 等于把上面两步合成一条。

## 结构

| 路径 | 作用 |
| --- | --- |
| `_config.yml` | 站点配置：标题、作者、url、deploy 目标 |
| `_config.landscape.yml` | 主题 landscape 的配置 |
| `source/_posts/` | 文章正文（Markdown） |
| `scaffolds/` | `hexo new` 用的模板 |
| `themes/` | 本地主题目录，目前用 npm 安装的 `hexo-theme-landscape`，所以这里是空的 |
| `public/`、`.deploy_git/` | 构建产物，不入库 |
