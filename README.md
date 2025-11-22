# 项目：快速上线示例

这是一个用于演示如何快速把本地静态站点上线的仓库。

内容：

- `index.html` — 主页
- `ga-learn.js` — 项目脚本
- `package.json` — 项目元信息（如有）

快速步骤摘要（可选用 gh CLI 或网页版）：

1. 初始化并提交（已在本仓库执行）：

   - git init
   - git add .
   - git commit -m "Initial commit"

2. 在 GitHub 上创建远程仓库并推送（CLI）:

   - gh repo create <repo-name> --public --source=. --remote=origin --push
     或手动在 GitHub 新建仓库，然后运行：
   - git remote add origin https://github.com/<你的用户名>/<仓库名>.git
   - git branch -M main
   - git push -u origin main

3. 部署（快速推荐）：
   - GitHub Pages：在仓库设置中启用 Pages（branch: main，目录: / (root) 或 /docs）
   - Netlify / Vercel：连接 GitHub 仓库，自动构建并部署

如需我代替在本机用 gh CLI 创建并推送仓库，请允许我检测本机是否安装 `gh`（接下来会做检测）。
