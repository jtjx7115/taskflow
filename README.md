# TaskFlow 任务清单

一个简洁美观、开箱即用的任务管理单页应用，由纯 HTML / CSS / JavaScript 编写，无需构建工具。

## 功能

- 添加任务（高 / 中 / 低优先级）
- 切换完成状态、删除任务
- 按「全部 / 进行中 / 已完成」筛选
- 一键清除已完成任务
- 任务统计（全部 / 进行中 / 已完成）
- 数据通过 `localStorage` 保存在浏览器本地，刷新不丢失

## 本地预览

直接双击 `index.html`，或在本目录启动静态服务器：

```bash
npx serve .
# 或
python -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 部署到 GitHub Pages

1. 在 GitHub 上创建一个名为 `<用户名>.github.io` 的仓库（用户主页站点），或任意名称的仓库（项目站点）。
2. 将本目录代码推送到该仓库的 `main` 分支。
3. 进入仓库 **Settings → Pages**。
   - Source 选择 `Deploy from a branch`
   - Branch 选择 `main` / `/ (root)`，保存。
4. 等待几十秒后即可访问：
   - 用户主页站点：`https://<用户名>.github.io`
   - 项目站点：`https://<用户名>.github.io/<仓库名>/`

也可以直接用 GitHub CLI 一键部署（需先 `gh auth login`）：

```bash
gh repo create taskflow --public --source=. --remote=origin --push
gh api repos/<用户名>/taskflow/pages -X POST -f 'source[branch]=main' -f 'source[path]=/'
```
