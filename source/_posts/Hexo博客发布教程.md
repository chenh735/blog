---
title: Hexo 博客发布教程：从写文章到 GitHub Pages 上线
date: 2026-05-14 22:45:00
categories:
  - 博客
tags:
  - Hexo
  - GitHub Pages
  - pnpm
---

这篇文章记录一下我现在这套 Hexo 博客的发布流程。我的博客使用 Hexo 生成静态文件，再把生成结果同步到 GitHub Pages 仓库。

## 目录结构

我本地有两个重要目录：

```text
C:\Project\blog\hexo\blog-source
C:\Project\blog\chenh735.github.io
```

第一个目录是 Hexo 源工程，平时写文章、改主题配置都在这里进行。

第二个目录是 GitHub Pages 发布仓库，里面放的是 Hexo 生成后的静态文件。这个目录会被推送到 GitHub，然后由 GitHub Pages 展示到网上。

整体关系可以理解为：

```text
blog-source/source/_posts 写 Markdown 文章
  ↓
hexo generate 生成 public 静态文件
  ↓
把 public 同步到 chenh735.github.io
  ↓
git push 到 GitHub
  ↓
GitHub Pages 自动上线
```

## 准备工作

我的电脑上使用 pnpm，所以执行 Hexo 命令时使用：

```powershell
pnpm.cmd exec hexo ...
```

这里使用 `pnpm.cmd`，是为了避免 PowerShell 执行策略拦截 `.ps1` 脚本。

先进入 Hexo 源工程：

```powershell
cd C:\Project\blog\hexo\blog-source
```

如果是第一次拉取或第一次初始化项目，需要安装依赖：

```powershell
pnpm.cmd install
```

## 新建文章

使用下面的命令新建一篇文章：

```powershell
pnpm.cmd exec hexo new post "我的文章标题"
```

命令执行后，会在这里生成一个 Markdown 文件：

```text
C:\Project\blog\hexo\blog-source\source\_posts
```

例如：

```text
source/_posts/我的文章标题.md
```

文章开头一般会有 front matter：

```markdown
---
title: 我的文章标题
date: 2026-05-14 22:45:00
categories:
  - 博客
tags:
  - Hexo
---
```

下面就可以正常写 Markdown 正文了。

## 本地预览

写完文章后，先在本地预览：

```powershell
pnpm.cmd exec hexo server
```

然后打开浏览器访问：

```text
http://localhost:4000/
```

确认首页、文章页、图片、分类、标签都正常后，再准备发布。

如果服务正在运行，想停止它，可以在 PowerShell 窗口按：

```text
Ctrl + C
```

## 生成静态文件

确认内容没问题后，先清理旧生成结果：

```powershell
pnpm.cmd exec hexo clean
```

再重新生成：

```powershell
pnpm.cmd exec hexo generate
```

生成后的静态文件会出现在：

```text
C:\Project\blog\hexo\blog-source\public
```

注意：`public` 是生成结果，不是写文章的地方。真正的文章源文件在：

```text
source/_posts
```

## 同步到 GitHub Pages 仓库

生成完成后，把 `public` 目录同步到发布仓库：

```powershell
robocopy C:\Project\blog\hexo\blog-source\public C:\Project\blog\chenh735.github.io /MIR /XD .git /XF CNAME .nojekyll
```

这个命令的含义是：

```text
/MIR      镜像同步，让发布目录和 public 保持一致
/XD .git  不删除发布仓库里的 .git 目录
/XF       保留 CNAME、.nojekyll 等特殊文件
```

需要注意：`/MIR` 会删除发布目录中 public 没有的文件。所以一定要确保旧文章也已经存在于 `source/_posts` 中，否则重新生成后旧文章会从发布结果中消失。

## 提交并推送

同步完成后，进入发布仓库：

```powershell
cd C:\Project\blog\chenh735.github.io
```

查看变化：

```powershell
git status
```

提交：

```powershell
git add .
git commit -m "Update blog"
```

推送到 GitHub：

```powershell
git push
```

推送成功后，等待 GitHub Pages 自动部署。通常 1 到 3 分钟后访问博客地址即可看到更新：

```text
https://chenh735.github.io/
```

如果页面还是旧内容，可以尝试强制刷新：

```text
Ctrl + F5
```

## 删除文章

删除文章也应该删除源文件，而不是直接删发布目录里的 HTML。

进入文章目录：

```powershell
cd C:\Project\blog\hexo\blog-source
Get-ChildItem .\source\_posts
```

删除对应 Markdown 文件：

```powershell
Remove-Item ".\source\_posts\文章文件名.md"
```

然后重新生成、同步、提交、推送：

```powershell
pnpm.cmd exec hexo clean
pnpm.cmd exec hexo generate
robocopy C:\Project\blog\hexo\blog-source\public C:\Project\blog\chenh735.github.io /MIR /XD .git /XF CNAME .nojekyll
cd C:\Project\blog\chenh735.github.io
git add .
git commit -m "Remove post"
git push
```

## 常见问题

### hexo 命令找不到

如果直接执行：

```powershell
hexo new post "文章标题"
```

提示找不到 `hexo`，可以改用：

```powershell
pnpm.cmd exec hexo new post "文章标题"
```

因为 Hexo 已经作为项目依赖安装在源工程里，不一定需要全局安装。

### npm 或 pnpm 被 PowerShell 拦截

如果 PowerShell 提示 `.ps1` 脚本无法运行，可以使用 `.cmd` 版本：

```powershell
pnpm.cmd -v
pnpm.cmd exec hexo generate
```

### 背景图和头像没有显示

我的 Butterfly 主题配置在：

```text
C:\Project\blog\hexo\blog-source\_config.butterfly.yml
```

头像和背景图配置类似：

```yaml
avatar:
  img: /images/image2.png

background: /images/image1.jpg
```

图片文件放在：

```text
C:\Project\blog\hexo\blog-source\source\images
```

生成后会出现在：

```text
public/images
```

## 最常用命令汇总

日常发布一篇文章时，常用流程如下：

```powershell
cd C:\Project\blog\hexo\blog-source
pnpm.cmd exec hexo new post "文章标题"

# 写完文章后
pnpm.cmd exec hexo clean
pnpm.cmd exec hexo generate

robocopy C:\Project\blog\hexo\blog-source\public C:\Project\blog\chenh735.github.io /MIR /XD .git /XF CNAME .nojekyll

cd C:\Project\blog\chenh735.github.io
git add .
git commit -m "Update blog"
git push
```

只要记住一句话就够了：

```text
写文章改 source/_posts，发布网站推 chenh735.github.io。
```
