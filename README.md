# 个人主页

李英龙的个人主页。当前为纯白空白页面，使用原生 HTML/CSS，无需安装依赖或构建。

## 文件

- `site/index.html`：页面内容。
- `site/assets/style.css`：页面样式。
- `.github/workflows/pages.yml`：手动发布 GitHub Pages，仅上传 `site/`。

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

## 将来发布到 GitHub Pages

仓库初始为私有，尚未启用 Pages。提交代码不会自动发布。

1. 个人私有仓库使用 Pages 需要 GitHub Pro 等支持的套餐；GitHub Free 需使用公开仓库。是否升级套餐或公开仓库，由仓库所有者届时决定。
2. 打开仓库 **Settings → Pages → Build and deployment → Source**，选择 **GitHub Actions**。
3. 打开 **Actions → Publish GitHub Pages → Run workflow**，选择 `main` 并运行。
4. 等待工作流成功，访问 `https://dragonylee.github.io/homepage/`。

后续修改推送后，重新运行该工作流即可发布。网站发布后网页内容公开可访问，即使源码仓库保持私有。

若未来希望使用根网址 `https://dragonylee.github.io/`，需要将仓库命名为 `dragonylee.github.io`；当前按项目文件夹名使用 `homepage`。

官方说明：https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages
