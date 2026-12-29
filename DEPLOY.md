# 发布到 GitHub Pages

这个目录是一套可公开访问的静态网站，不需要 Node、构建命令、数据库或后端。页面不包含 JavaScript、Cookie 或第三方嵌入。

## 当前发布位置（2026-12-29）

- 仓库：<https://github.com/or1etap/skyloom-launcher>（Public）
- Pages 地址：<https://or1etap.github.io/skyloom-launcher/>
- 隐私政策：<https://or1etap.github.io/skyloom-launcher/privacy.html>
- 发布方式：仓库 `main` 分支根目录，GitHub Pages Source = Deploy from a branch / `main` / `/ (root)`（legacy）
- 本目录中的 `index.html`、`privacy.html`、`styles.css`、`assets/`、`README.md`、`DEPLOY.md` 对应仓库根目录；`.nojekyll` 也一并上传。不要把 `github-pages/` 文件夹本身放成仓库根目录下的子目录。

## 两个发布通道必须分开写

| 通道 | 版本 | 功能边界 | 当前分发位置 |
| --- | --- | --- | --- |
| 公开版（Public build） | `0.2.1` | 可选本地离线档案、Microsoft 正版登录、公开启动器自更新 | 由苍穹社渠道分发；尚未上传 GitHub Releases / 文件服务器更新源 |
| AppID 审核版（AppID review build） | `0.3.0-appid-review.1` | 仅 Microsoft 账号；无离线入口、无公开启动器自更新；未签名 | GitHub 预发布 <https://github.com/or1etap/skyloom-launcher/releases/tag/v0.3.0-appid-review.1> |

公开版仍是通用版本，不能把它改称或当作审核包；审核版不能配置公开版的 `update-0.2.1.json`。主页和隐私政策必须持续保持上述区分，并写明审核版是未签名预发布。

## 发布页面

1. 修改本目录的页面和文档，完成下面的本地自检。
2. 将改动同步到 `or1etap/skyloom-launcher` 的 `main` 分支根目录（GitHub 网页上传或 Git 推送均可）。不要把改动上传成根目录下的 `github-pages/` 子目录。
3. 等待仓库的 `pages-build-deployment` 完成，然后打开主页和隐私政策逐项核对：
   - 桌面和手机宽度下导航、标题、卡片、按钮不溢出；
   - 公开版/审核版版本号与功能区别可见，下载按钮只指向实际存在的审核版预发布页；
   - 不再出现 `/releases/latest`（仓库当前只有预发布，没有稳定 Latest）；
   - `privacy.html` 已注明离线档案只属于公开版、审核版不使用公开更新器。
4. 用无痕窗口、未登录 GitHub 再打开一次，确认访客可见。页面源码可再确认两个版本号、审核版预发布链接和“unsigned pre-release”字样。

## Release 说明维护

- 审核预发布使用独立标签和独立资产名（`*-review-setup.exe`、`*-review-portable.exe`、`SHA256SUMS.txt`、审核说明），不要覆盖公开版产物。
- 若以后公开上传公开版 `0.2.1`，应另建稳定 Release（例如 `v0.2.1`），在 Release notes 明确写出“支持可选离线档案、支持公开自更新”，附独立校验值；不要挂到审核版预发布下。发布后更新主页公开版本卡片的分发说明。
- 审核说明与校验信息可继续通过 `baijing040430@126.com` 提供；邮件里附版本边界、SHA-256 和隐私政策链接。

## 合规与文案检查

- AppID 审核版仅允许 Microsoft 正版账号，不含离线档案入口/启动路径，不使用公开启动器自更新；其 GitHub 发布必须明确标为预发布、未签名。
- 公开版保留可选离线档案（面向本地单人使用）和公开更新器；页面、隐私政策和 Release notes 必须显著区分，不得让访客误以为公开版就是审核包。
- `privacy.html` 的生效日期与分通道说明要和实际公开的构建同步；如果任一构建的账号、存储或网络功能变化，同步更新该页。

## 本地自检

无需安装依赖，直接用浏览器打开 `index.html` 和 `privacy.html`。建议检查：

- 页面加载全部 4 张图片：`assets/icon.png`、`home-greg.png`、`home-create.png`、`microsoft-sign-in.png`。
- 桌面与手机宽度下导航、标题、发布通道卡片、按钮不溢出。
- 所有本地链接与 `mailto:` 可用；外部链接为实际存在的 GitHub 页面。
- `privacy.html` 的生效日期、离线档案说明和更新器说明与版本边界一致。

## GitHub Actions

当前用 Pages 分支发布即可，不需要自定义 Actions 工作流；仓库的 `pages-build-deployment` 是 GitHub Pages 内置工作流。若以后改用 Actions 官方部署，需要具备 `workflow` 权限的凭据，并先验证新流程不会覆盖发布内容。
