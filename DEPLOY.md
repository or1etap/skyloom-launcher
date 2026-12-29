# 发布到 GitHub Pages

这个目录是一套可公开访问的静态网站，不需要 Node、构建命令、数据库或后端。页面不包含 JavaScript、Cookie 或第三方嵌入。

## 当前发布位置（2026-12-29）

- 仓库：<https://github.com/or1etap/skyloom-launcher>（Public）
- Pages 地址：<https://or1etap.github.io/skyloom-launcher/>
- 隐私政策：<https://or1etap.github.io/skyloom-launcher/privacy.html>
- 固定更新源：<https://or1etap.github.io/skyloom-launcher/update.json>
- 固定下载目录：<https://or1etap.github.io/skyloom-launcher/downloads/>
- 当前版本：**1.0.1**（正式版，未签名，仅 Microsoft 正版账号、无离线模式）
- Release：<https://github.com/or1etap/skyloom-launcher/releases/tag/v1.0.1>（非预发布，GitHub Current/Latest）
- 发布方式：仓库 `main` 分支根目录，GitHub Pages Source = Deploy from a branch / `main` / `/ (root)`（legacy）
- 本目录中的 `index.html`、`privacy.html`、`styles.css`、`assets/`、`downloads/`、`update.json`、`README.md`、`DEPLOY.md` 对应仓库根目录；`.nojekyll` 也一并上传。不要把 `github-pages/` 文件夹本身放成仓库根目录下的子目录。

## 当前发布边界

| 版本 | 通道与功能边界 | 分发位置 |
| --- | --- | --- |
| `1.0.1` | 当前正式版；仅 Microsoft 正版账号，无离线档案入口/启动路径；自动下载源选择与慢速镜像回退；保留启动器更新；未签名 | GitHub Latest <https://github.com/or1etap/skyloom-launcher/releases/tag/v1.0.1>，版本化归档；网站 `downloads/` 稳定别名与 `update.json` 用于实际下载/更新 |
| 历史 `1.0.0` | 上一正式版；仅 Microsoft 正版账号、无离线；默认更新源为空 | 旧 GitHub Release，仅作回退/历史记录 |
| 历史 `0.3.0-appid-review.1` | 审核版预发布，已由 1.0.0/1.0.1 取代 | 旧 GitHub 预发布，仅作历史记录 |
| 历史 `0.2.1` 及更早 | 旧公开版，含可选离线档案；已由 1.0.0/1.0.1 取代 | 旧渠道/本地备份，不作为当前下载 |

主页和隐私政策必须保持与当前 1.0.1 包一致：**Microsoft-only、无离线、未签名**。不得把 `0.2.1` 当作当前正式版，也不得把 `1.0.1` 描述为已签名或微软官方背书。不得自行改动文件服务器上的 `www`。

## 1.0.1 发布资产

| 文件 | 字节 | SHA-256 |
| --- | ---: | --- |
| `Skyloom-win-x64-setup.exe` / `Skyloom-1.0.1-win-x64-setup.exe` | 90,710,933 | `48c7b89a8fc98a612e1a323f31f119a2ddbd0663265cddd65590ffa777d6a7fc` |
| `Skyloom-win-x64-portable.exe` / `Skyloom-1.0.1-win-x64-portable.exe` | 82,450,875 | `2775fc1d3533d6781af4f03f208d5700e3f4ca5c87d689da0702c0f6ba24f77e` |

- GitHub Release 保留版本化归档；`main` 分支的 `downloads/` 保存稳定别名的同内容副本，`update.json` 的 `url` 指向稳定别名。
- 自更新 feed 先校验版本、HTTPS、大小与 SHA-256；下载安装包到 `userData/updates/*.part`，校验通过才改名为 `.exe`；失败时删除 `.part`，不启动安装器。
- `https://or1etap.github.io/skyloom-launcher/update.json` 可用 `Cache-Control: no-cache` 复核；修改 feed 后至少等待一次 Pages 构建完成，再核对线上逐字节摘要与本地一致。
- 默认更新源在 `1.0.1` 的 `src/main/updater.ts`/设置存储中固定为上述 feed；`1.0.0` 默认更新源为空，升级时需手动填入一次。

## 发布页面

1. 修改本目录的页面和文档，完成下面的本地自检。
2. 将改动同步到 `or1etap/skyloom-launcher` 的 `main` 分支根目录（GitHub 网页上传、Git 推送或 GitHub API 均可）。不要把改动上传成根目录下的 `github-pages/` 子目录。
3. 等待仓库的 `pages-build-deployment` 完成，然后打开主页和隐私政策逐项核对：
   - 桌面和手机宽度下导航、标题、卡片、按钮不溢出；
   - 主页只展示当前 `1.0.1` 的安装包与便携版；按钮指向稳定 `downloads/` 地址，Release notes 指向 `v1.0.1`，校验文件可下载；
   - 页面明确标注未签名、仅 Microsoft 正版账号、无离线模式，并链接到 `v1.0.1` 的 Release notes、完整校验文件与隐私政策；
   - 不再出现旧的 `0.2.1` 公开版/`0.3.0-appid-review.1` 审核版双通道介绍、旧预发布链接或 `/releases/latest` 旧说明；
   - `privacy.html` 的生效日期与 1.0.1 的账号、存储、网络、下载源、代理与更新器说明一致。
4. 用无痕窗口、未登录 GitHub 再打开一次，确认访客可见。页面源码可再确认版本号、未签名字样、正式 Release 链接和资产链接。

## Release 说明维护

- 正式发布使用稳定标签（当前 `v1.0.1`）和非预发布 Release；正文、安装包、便携版、校验文件、`update-1.0.1.json` 与 `update.json` 随同发布并保持与 `main` 分支同内容。
- 后续版本使用新标签与新资产名，不覆盖旧版本的版本化安装包、校验值或更新元数据；旧版仍可作为回退。稳定别名 `downloads/` 和 `update.json` 只服务当前正式版。
- Release notes 必须写明版本号、Microsoft-only/无离线边界、未签名状态、系统与联网要求、SHA-256 和使用风险；不能写“已签名”“微软官方认证/合作”等无依据表述。
- 如果只更新站点文档而没有发新版，不要把站点 commit 写得像新安装包已发布；页面上的版本号必须与 Release 实际资产一致。
- 修改 `update.json` 后同步更新 GitHub Release 的 `update.json` / `update-1.0.1.json` 附件，避免归档资产与固定 feed 不一致。

## 合规与文案检查

- 当前 1.0.1 仅允许 Microsoft 正版账号，不含离线档案入口/启动路径；隐私政策不得再写“离线档案属于当前版本”。
- 所有分发文件保持未签名标注；如将来完成签名，需重新构建、重算哈希并更新页面与 Release，不能只改文案。
- `privacy.html` 的生效日期应与实际版本或处理方式变更同步；账号、存储、网络、下载源或更新功能变化时更新该页。
- 不将 AppID 审核完成通知表述为微软对产品的官方认证或合作背书。

## 本地自检

无需安装依赖，直接用浏览器打开 `index.html` 和 `privacy.html`。建议检查：

- 页面加载全部 4 张图片：`assets/icon.png`、`home-greg.png`、`home-create.png`、`microsoft-sign-in.png`。
- 桌面与手机宽度下导航、标题、下载卡片、按钮不溢出。
- 所有本地链接、`mailto:` 与外部 GitHub 链接可用；稳定下载链接、校验文件与 Release 资产链接返回 200 且大小与页面一致。
- `privacy.html` 的生效日期、仅 Microsoft 账号、无离线档案、下载源/代理与更新器说明和 1.0.1 一致。
- 连接代理时也可用 `curl -x http://127.0.0.1:7897` 复核固定下载地址与 SHA-256；页面不要求访客使用代理。
- 更新 feed 的 End-to-End 验证：安装 1.0.1 后检查更新应显示已是最新；从 1.0.0 填入固定 feed 后应看到 1.0.1 可用并完成下载、校验、重启；不要把“校验失败/中断/安装器启动失败”当作成功回滚，1.0.1 会删除临时下载并保留当前版本和重试能力。

## GitHub Actions

当前用 Pages 分支发布即可，不需要自定义 Actions 工作流；仓库的 `pages-build-deployment` 是 GitHub Pages 内置工作流。若以后改用 Actions 官方部署，需要具备 `workflow` 权限的凭据，并先验证新流程不会覆盖发布内容。
