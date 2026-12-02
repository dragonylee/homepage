# 个人主页

李英龙的个人主页。当前为纯白空白页面，使用原生 HTML/CSS，无需安装依赖或构建。

## 文件

- `site/index.html`：页面内容。
- `site/assets/style.css`：页面样式。
- `.github/workflows/pages.yml`：自动或手动发布 GitHub Pages，仅上传 `site/`。

图片、脚本等静态资源放在 `site/assets/` 中，使用相对路径，以兼容 `/homepage/` 子路径。

## 本地预览

在项目目录执行：

```bash
python3 -m http.server 8000 --bind 127.0.0.1 --directory site
```

浏览器打开 `http://127.0.0.1:8000`。若在远程机器运行，先转发 8000 端口。

## 保存更新

```bash
git add site README.md .github
git commit -m "Update homepage"
git push
```

## 发布到 GitHub Pages

仓库为公开仓库，使用免费的 GitHub Pages，以 GitHub Actions 作为发布来源。

1. 将 `site/` 或发布工作流的修改推送到 `main`，自动触发发布。
2. 也可以打开 **Actions → Publish GitHub Pages → Run workflow**，选择 `main` 手动运行。
3. 等待工作流成功，访问 `https://dragonylee.github.io/homepage/`。

仓库和网页内容均公开。不要提交密码、Token 或其他私密资料。仅修改 README 不触发自动发布。

若未来希望使用根网址 `https://dragonylee.github.io/`，需要将仓库命名为 `dragonylee.github.io`；当前按项目文件夹名使用 `homepage`。

官方说明：https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages
