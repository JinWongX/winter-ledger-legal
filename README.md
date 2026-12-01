# Pages 发布步骤（制作人 5 步，约 10 分钟）

目标：拿到两个**公开可访问**的 URL：
- 隐私政策：`https://<你的GitHub用户名>.github.io/<仓库名>/privacy.html`
- 支持页：`https://<你的GitHub用户名>.github.io/<仓库名>/support.html`

> 为什么不能放本仓库：本项目仓库是**私有**的，GitHub Pages 免费额度只对公开库生效（私有库 Pages 需付费计划）。所以另开一个**只放这两页 HTML 的小公开库**，不涉及任何游戏代码或素材。

## 步骤

1. 新建公开仓库：GitHub → New repository → 名称 `winter-ledger-legal` → **Public** → 勾选 "Add a README" → Create。
2. 上传三个文件（网页拖拽即可）：把 `docs/pmo/store/pages/` 里的
   - `privacy.html` → 改名上传为 `privacy.html`
   - `support.html` → `support.html`
   - `index.html` → `index.html`（可选，落地页）
3. 开 Pages：仓库 → **Settings → Pages** → Source 选 `Deploy from a branch` → Branch `main` / `/ (root)` → Save。
4. 等 1–2 分钟，页面顶部会出现访问地址：`https://<用户名>.github.io/winter-ledger-legal/`。
5. 把两个 URL 回填到 `docs/pmo/store/metadata.md` 的「支持 URL / 隐私政策 URL」，并告诉 PM；PM 再填进 App Store Connect。

## 上传前必须替换的占位符

| 占位符 | 替换为 |
|---|---|
| `mtaota@gmail.com` | 一个真实可收信的邮箱（建议为本项目单开一个，不要用主邮箱） |
| `© 2026 <LEGAL_NAME>`（在 metadata.md 里） | 你的法定名 / 工作室名 |

## 验收判据

- 手机 4G（非 Wi-Fi）打开两个 URL 都能正常显示；
- 页面内不出现任何本机路径、内部代号、未发布内容；
- 隐私政策内容与 App 实际行为一致（不收集、无网络、无第三方 SDK）。
