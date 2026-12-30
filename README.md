# AI 工作台（静态站）

`index.html` 是情报台首屏入口；正文按分块放在 `assets/docs/`，全文搜索索引按需加载。项目工坊的静态产物放在 `apps/<slug>/`。

非单文件构建还会包含 `daily/`、`weekly/` 简报原文，页面里「打开原文件」指向它们。

## 本地预览

直接双击 `index.html` 即可；如要让 `daily/` 里的 .md 在新标签正常打开，建议起个本地服务：

```bash
python -m http.server 8000
# 打开 http://localhost:8000/
```

## 发布到 GitHub Pages

1. 在 GitHub 新建公开仓库（例如 `ai-intel`），不要勾选初始化 README。
2. 在本目录执行：

```bash
git init
git add -A
git commit -m "publish: AI 情报台"
git branch -M main
git remote add origin https://github.com/<你的用户名>/ai-intel.git
git push -u origin main
```

3. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，Branch 选 `main` / `/ (root)`，保存。
4. 一两分钟后访问 `https://<你的用户名>.github.io/ai-intel/`。

推 `main` 就会自动重新发布，无需再改 Pages 设置。

## 发布到 Gitee Pages

1. 在 Gitee 新建**公开**仓库，完成实名认证（Gitee Pages 要求实名）。
2. 同样 `git init / add / commit / remote add / push`，注意 Gitee 默认分支多为 `master`。
3. 仓库页 → 服务 → Gitee Pages → 部署分支选 `master`、部署目录留空 → 启动服务。
4. 地址形如 `https://<你的用户名>.gitee.io/<仓库名>/`。

Gitee Pages 每次推送后需要在 Gitee Pages 页面点一次「更新」，且免费版对访问量、审核有额外限制；长期托管优先选 GitHub Pages。

## 重新生成

在 `agent-pipeline/v1` 下运行 `python build_viewer.py`，会同时刷新：
- `output/viewer/index.html`（本地预览版，链接指向 `../daily/`）
- `output/site/`（发布版，链接指向 `daily/`）
