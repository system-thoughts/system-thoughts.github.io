# System thoughts blog

[![Publish Hexo blog](https://github.com/system-thoughts/system-thoughts.github.io/actions/workflows/deploy.yml/badge.svg)](https://github.com/system-thoughts/system-thoughts.github.io/actions/workflows/deploy.yml)

记录操作系统、Linux内核及计算机体系结构相关内容。网站地址：[www.justhack.fun](https://www.justhack.fun/)。

## 发布流程

```text
文章Markdown及同名附件目录
  → 推送到master
  → GitHub Actions拉取源码和主题子模块
  → npm ci安装锁定的依赖
  → Hexo生成public/
  → 上传Pages构建产物
  → GitHub Pages发布网站
```

工作流配置在[.github/workflows/deploy.yml](.github/workflows/deploy.yml)。`master`每次收到推送都会自动构建和发布，也可以在Actions页面选择“Run workflow”手动运行。到[Actions页面](https://github.com/system-thoughts/system-thoughts.github.io/actions/workflows/deploy.yml)查看`build`、`deploy`两个任务，失败时打开对应步骤的日志。

GitHub仓库的Settings → Pages → Build and deployment → Source使用“GitHub Actions”。部署使用工作流自动提供的`GITHUB_TOKEN`与OIDC，不需要手动配置部署PAT。`source/CNAME`继续保存自定义域名。

原流程是Travis读取`.travis.yml`，生成静态文件并推送到`gh-pages`。2026-12-11发布时，Travis因账户积分不足拒绝构建，现已迁移至GitHub Actions；旧`gh-pages`分支保留历史内容，不再作为新流程的发布源。历史文章中的Travis配置不代表当前配置。

## 写文章与本地预览

首次准备环境：

```bash
git clone --recurse-submodules git@github.com:system-thoughts/system-thoughts.github.io.git
cd system-thoughts.github.io
nvm install
nvm use
npm ci
```

已有工作区则先同步当前发布分支，再执行`git submodule update --init --recursive`。同步前检查`git status`及本地未推送提交，保留正在编辑的内容。

创建文章时使用Hexo命令，它会同时创建Markdown和同名附件目录：

```bash
npx hexo new post '文章标题'
```

文章位于`source/_posts/`，图片等附件放入同名目录。`published: false`表示暂不生成公开文章；发布前改为`published: true`，或使用Hexo默认的发布状态。正文图片使用`文章目录/图片.svg`这样的相对路径，兼容本地Markdown预览与现有图片插件。

```bash
npm run build
npm run server
```

打开本地预览，确认文章与图片正常。只提交本次文章及附件，例如：

```bash
git add -- 'source/_posts/文章文件名.md' 'source/_posts/同名附件目录/'
git diff --cached --stat
git commit -m 'Publish article'
git push origin HEAD:master
```

上述推送应从与远程`master`同步的发布分支执行。`public/`、`node_modules/`无需提交；`source/_drafts/`中的笔记也不需要随文章发布。更新依赖时同时提交`package.json`与`package-lock.json`，CI使用`npm ci`按锁文件安装。
