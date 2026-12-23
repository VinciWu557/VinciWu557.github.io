# VinciWu557.github.io

个人博客。Hexo 源码在这个分支（`main`），渲染好的静态文件发布在 `gh-pages` 分支，GitHub Pages 从 `gh-pages` 提供服务：https://VinciWu557.github.io/

## 依赖

```bash
pnpm install
```

需要 pnpm 11。项目根目录的 `pnpm-workspace.yaml` 把本目录声明为独立 workspace，这样 `pnpm` 不会去找上层的 `~/workspace/pnpm-workspace.yaml`；同时也在这里放行 `hexo-util` 的 postinstall 脚本。

## 写文章

```bash
pnpm exec hexo new post "文章标题"   # 生成 source/_posts/文章标题.md
```

`pnpm exec hexo new post "first-post"` 先生成英文文件名，再把文件里的 `title` 改成中文，文章网址就是 `/年/月/日/first-post/`。`_config.yml` 的 `permalink: :year/:month/:day/:title/` 里的 `:title` 取的是文件名，不取 front matter 的标题；文件名用中文时网址会被编码成 `%E4%BD%A0%E5%A5%BD`，能访问但不好看。

生成的文件长这样：

```markdown
---
title: 文章标题
date: 2026-11-25 14:32:00
tags:
---

正文写在这里，用 Markdown。
```

`---` 之间是文章头信息：

| 字段 | 作用 |
| --- | --- |
| `title` | 文章标题，首页和文章页显示这个 |
| `date` | 发布时间，首页按时间倒序排 |
| `tags` | 标签，写 `tags: [Hexo, 折腾]` 或多行列表都行 |
| `categories` | 分类，可选，例如 `categories: 随笔` |

`---` 之后全部是正文。`source/_posts/hello.md` 是占位文章，新建第一篇之后可以删掉，但 `source/_posts/` 里至少要留一篇，否则首页不会生成 `index.html`。

只写草稿、先不放进站点：

```bash
pnpm exec hexo new draft "草稿标题"      # 存到 source/_drafts/
pnpm exec hexo publish draft "草稿标题"  # 写完后转成正式文章
```

## 本地预览

```bash
pnpm server        # 等于 pnpm exec hexo server
```

浏览器打开 http://localhost:4000 。改完文件刷新页面即可，没变化就按 `Ctrl+C` 停掉重新运行。

## 发布

```bash
pnpm build         # 等于 hexo generate，渲染到 public/
pnpm deploy        # 等于 hexo deploy，把 public/ 推到 gh-pages
```

也可以一条命令：`pnpm exec hexo deploy --generate`。

发布成功后等一两分钟，打开 https://VinciWu557.github.io/ 。deploy 用 SSH 推送到 `git@github.com:VinciWu557/VinciWu557.github.io.git`，需要本机配好 SSH key。第一次运行会生成 `.deploy_git/`，已在 `.gitignore` 里，不用管。

## 源文件要另外提交

`deploy` 只推渲染后的 `public/`，不会把 `.md` 源文件推上去。文章和配置要在 `main` 分支单独提交：

```bash
git add source/_posts/ pnpm-lock.yaml
git commit -m "Add first post"
git push origin main
```

## 结构

| 路径 | 作用 |
| --- | --- |
| `_config.yml` | 站点配置：标题、作者、url、deploy 目标 |
| `_config.landscape.yml` | 主题 landscape 的配置 |
| `source/_posts/` | 文章正文（Markdown） |
| `scaffolds/` | `hexo new` 用的模板 |
| `themes/` | 本地主题目录，目前用 npm 安装的 `hexo-theme-landscape`，所以这里是空的 |
| `public/`、`.deploy_git/` | 构建产物，不入库 |

## 注意

不要手改 `public/` 里的文件，它是构建产物，重新生成就被覆盖。要改就改 `source/`、`_config.yml` 或主题配置。`pnpm clean`（`hexo clean`）会清掉 `public/`，属正常操作。
