# 发布到 GitHub Pages 与固定公网更新源

这个目录是一套可公开访问的静态网站，不需要 Node、构建命令、数据库或后端。页面不包含 JavaScript、Cookie 或第三方嵌入。

## 当前发布位置（2026-12-30）

- 仓库：<https://github.com/or1etap/skyloom-launcher>（Public）
- Pages 地址：<https://or1etap.github.io/skyloom-launcher/>
- 隐私政策：<https://or1etap.github.io/skyloom-launcher/privacy.html>
- 当前版本：**1.0.7**（正式版，未签名，仅 Microsoft 正版账号、无离线模式）
- Release：<https://github.com/or1etap/skyloom-launcher/releases/tag/v1.0.7>（非预发布）
- 发布方式：仓库 `main` 分支根目录，GitHub Pages Source = Deploy from a branch / `main` / `/ (root)`（legacy）
- 本目录中的 `index.html`、`privacy.html`、`styles.css`、`assets/`、`downloads/`、`update.json`、`README.md`、`DEPLOY.md` 对应仓库根目录；`.nojekyll` 也一并上传。不要把 `github-pages/` 文件夹本身放成仓库根目录下的子目录。

## 固定公网地址

| 用途 | 地址 | 说明 |
| --- | --- | --- |
| 1.0.2+ 默认更新源（服务器 IPv6 主源） | `http://[2409:8a02:2469:60e0:4ba1:2726:58e9:3dec]:18080/launcher/update.json` | 文件为服务器 `www/launcher/` 下的静态清单 |
| frp 备用更新源 | `https://frp-add.com:64611/launcher/update.json` | 服务器实际 frp 地址（SakuraFrp 自签 HTTPS，域名在客户端旧隧道兼容白名单内）；`frp-rug.com` 是错误地址，1.0.3 已修正 |
| GitHub Pages 兜底更新源 / 1.0.1 默认更新源 | `https://or1etap.github.io/skyloom-launcher/update.json` | 同时是 GitHub Release 的固定分发入口 |
| GitHub Pages 固定安装包 | `https://or1etap.github.io/skyloom-launcher/downloads/Skyloom-win-x64-setup.exe` | 1.0.7 的稳定别名，可按 `update.json` 核对 |
| GitHub Pages 固定便携版 | `https://or1etap.github.io/skyloom-launcher/downloads/Skyloom-win-x64-portable.exe` | 1.0.7 的稳定别名 |
| 服务器 IPv6 固定安装包 | `http://[2409:8a02:2469:60e0:4ba1:2726:58e9:3dec]:18080/launcher/downloads/Skyloom-win-x64-setup.exe` | 服务器主清单的 `url` |
| frp 固定安装包 | `https://frp-add.com:64611/launcher/downloads/Skyloom-win-x64-setup.exe` | 服务器主清单的第一备用镜像 |
| SHA-256 校验清单 | 各地址下的 `launcher/downloads/SHA256SUMS.txt` 或 Pages 的 `downloads/SHA256SUMS.txt` | 稳定别名，当前为 1.0.7 |

## 下载源与索引策略（1.0.7）

- Minecraft 本体文件在自动模式下优先请求 `https://us-west-01.mc-mirror.com`，失败回退官方源；BMCLAPI/custom/official 旧模式保留。
- 远程服务器索引按固定顺序尝试：服务器 IPv6 `index.json` → `https://frp-add.com:64611/index.json` → `https://or1etap.github.io/skyloom-launcher/index.json`。某个来源失败、超时或返回无效 JSON 时切换下一个，全部失败才回退上次成功缓存或内置索引。
- **GitHub 回退已部署**：Pages 同时发布根目录 `index.json`、`servers/` 静态资源树（Greg Odyssey、Create: Gear Feast、Create: Slow Living）以及 `launcher/` 下载文件；第三级 github 回退可实际返回有效索引与素材。
- 自更新安装器在旧卸载器运行前快照安装根中的用户文件，安装后恢复；新版卸载器只删除启动器自身文件。1.0.7 安装器仍不包含代码签名。
- 1.0.7 更新器先校验当前安装目录并显式传递 `SKYLOOM_UPDATE_INSTALL_DIR`。源安装目录缺失或为空时安装器按全新安装继续；备份失败仍会中止。若用户机器上的启动器目录已缺失，无法运行启动器自更新，应手动运行 1.0.7 安装包。
- 1.0.7 打包版数据目录默认跟随安装目录（`<安装目录>/data`）或便携版可执行文件目录（`<便携版目录>/data`），保留 `SKYLOOM_DATA_DIR` 覆盖；旧版 AppData 自管数据首次运行自动迁移并逐文件校验，旧 Chromium 缓存不迁移。

### 多源更新清单与旧版兼容

- `release/server-public/launcher/update.json`（部署到服务器 `www/launcher/update.json`，也保存在 `release/update.json`、`release/public/update.json`）：`url` 指向服务器 IPv6 固定安装包，`mirrors` 顺序为 **frp-add → GitHub Pages**。
- `github-pages/update.json`：`url` 指向 GitHub Pages 固定安装包，`mirrors` 顺序为 **服务器 IPv6 → frp-add**。1.0.1 更新器只识别单个 `url`，它默认检查 Pages 清单；让 Pages 清单指向 Pages 自身，可保证低版本用户仍能发现并升级到 1.0.7。
- 两份清单的 `version`、`size`、`sha256` 必须一致；仅主下载地址与镜像排列按上述发布位置设计。不要把 Pages 的 `update.json` 覆盖成服务器地址。
- 1.0.2+ 检查更新时按来源顺序尝试服务器 IPv6 → frp-add → GitHub Pages；下载安装包时依次尝试清单 `url` 和 `mirrors`，每源校验大小与 SHA-256，全部失败时清空待安装状态且不启动安装器。
- 1.0.7 更新器以 `/S --updated` 启动安装器并传递 `SKYLOOM_UPDATE_DATA_DIR` 与 `SKYLOOM_UPDATE_INSTALL_DIR`；若数据目录等于安装根或位于 `resources`/`locales` 等受管目录，会拒绝更新并保留当前版本。

## 当前发布边界

| 版本 | 通道与功能边界 | 分发位置 |
| --- | --- | --- |
| `1.0.7` | 当前正式版；启动内存每次按物理/可用内存自动选择（旧手动内存值被忽略）；数据目录跟随启动器安装目录/便携版目录，不再默认写 C 盘，旧版自管数据首次运行迁移并前后校验；保留 1.0.6 的 Modrinth 整合包同步与 Create: Slow Living、实例保护、mc-mirror 优先、三源索引与启动快显；仅 Microsoft 正版账号，无离线档案入口/启动路径；未签名 | GitHub Latest <https://github.com/or1etap/skyloom-launcher/releases/tag/v1.0.7>；服务器 IPv6 固定源；`frp-add.com:64611` 备用；GitHub Pages `downloads/` 与 `update.json` |
| 历史 `1.0.6` | 新增 Modrinth 整合包同步与 Create: Slow Living 上架；已由 1.0.7 取代 | GitHub Release `v1.0.6`；Pages 清单可发现 1.0.6 |
| 历史 `1.0.5` | 修复安装目录或卸载注册缺失时自更新误报备份失败，并保留实例保护；已由 1.0.6 取代 | GitHub Release `v1.0.5`；Pages 清单可发现新版本 |
| 历史 `1.0.4` | 修复安装器更新清空实例、mc-mirror 优先、三源索引与启动快显；但安装目录或卸载注册信息缺失时自更新会误报数据备份失败，已由 1.0.5 取代 | GitHub Release `v1.0.4`；Pages 清单可发现 1.0.5 |
| 历史 `1.0.3` | 修正 frp 备用源为 `frp-add.com:64611`，但安装器仍会在更新时递归清空安装根；已由 1.0.4 取代 | GitHub Release `v1.0.3`；Pages 清单可发现新版本 |
| 历史 `1.0.2` | 引入多源自更新，但内置 frp 备用域名为不可达的 `frp-rug.com` | GitHub Release `v1.0.2` |
| 历史 `1.0.1` / `1.0.0` | 仅 Microsoft 正版账号、无离线；旧更新源 | 旧 GitHub Release |
| 历史 `0.3.0-appid-review.1` / `0.2.1` 及更早 | 审核版预发布或含可选离线档案的公开版；已取代 | 旧渠道/本地备份，不作为当前下载 |

主页和隐私政策必须保持与当前 1.0.7 包一致：**Microsoft-only、无离线、未签名**。不得把正式版描述为已签名或微软官方背书。

## 1.0.7 发布资产

| 文件 | 字节 | SHA-256 |
| --- | ---: | --- |
| `Skyloom-win-x64-setup.exe` / `Skyloom-1.0.7-win-x64-setup.exe` | 90,725,188 | `516d37b802ae5f99656a6c98d75e33199a4240a7484531c4ac049985dff4355d` |
| `Skyloom-win-x64-portable.exe` / `Skyloom-1.0.7-win-x64-portable.exe` | 82,451,604 | `79fb0b5f88db6661844731b608fa7ec11190222a68c0439c06b4fae0b5790259` |

- GitHub Release 保留版本化归档；`main` 分支的 `downloads/` 保存稳定别名的同内容副本；服务器 `www/launcher/downloads/` 保存同一组稳定别名。
- 生成命令（PowerShell 中先将 Node 所在目录加入 `PATH`）：`node tools/build-official.mjs`、`node tools/prepare-public-release.mjs`。后者生成 `release/public/`、`release/server-public/launcher/` 并同步 `github-pages/downloads/` 与 `github-pages/update.json`。
- 服务器更新只增量同步 `release/server-public/launcher/` 到共享 `\\WIN-ET41IUBRA1O\SkyloomServer\www\launcher`，不覆盖网站根的其他内容。
- GitHub Release 附件包含：版本化 setup/portable、稳定别名 setup/portable、版本化与稳定 `SHA256SUMS.txt`、`update.json`、`update-1.0.7.json`，共 8 个；GitHub Release 上的 `update.json` / `update-1.0.7.json` 使用服务器主清单（与 Pages 的兜底清单不同但版本/大小/哈希一致）。
- 发布使用 GitHub CLI 或 HTTPS 凭据；不要把访问令牌写入远程地址、静态文件或文档。

## 发布页面与固定更新源

1. 修改本目录的页面和文档，完成本地自检。
2. 将改动同步到 `or1etap/skyloom-launcher` 的 `main` 分支根目录（Git 推送或 GitHub API 均可）。不要把改动上传成根目录下的 `github-pages/` 子目录。
3. 等待仓库的 `pages-build-deployment` 完成，然后核对主页、隐私政策和下载地址。
4. 回到服务器共享目录核对 `www/launcher/` 增量文件已到位；只更新该子目录。
5. 线上核对固定地址：服务器 IPv6、frp-add 与 Pages 的 `update.json` 均可下载且版本/大小/哈希一致；Pages `update.json` 的 `url` 必须仍指向 Pages 自身（旧版兼容），服务器 `update.json` 的 `url` 指向 IPv6 主源。`frp-add` 为自签 HTTPS，可用 `curl.exe -k` 从命令行核验其内容与字节哈希。

## Release 说明维护

- 正式发布使用稳定标签（当前 `v1.0.7`）和非预发布 Release；正文、安装包、便携版、校验文件、`update-1.0.7.json` 与 `update.json` 随同发布。版本化归档、稳定别名和 Pages/服务器静态文件必须同版本、同大小、同哈希。
- 后续版本使用新标签与新资产名，不覆盖旧版本的版本化安装包、校验值或更新元数据；旧版仍可作为回退。稳定别名 `downloads/` 和 `update.json` 只服务当前正式版。
- Release notes 必须写明版本号、Microsoft-only/无离线边界、未签名状态、系统与联网要求、SHA-256 和使用风险；不能写“已签名”“微软官方认证/合作”等无依据表述。
- 修改任一更新清单后，同步更新 GitHub Release 的 `update.json` / `update-<版本>.json` 附件与服务器 `launcher/update.json`，避免归档资产、固定 feed 和下载地址不一致；Pages 清单为旧版兼容保留自己的 `url`。

## 合规与文案检查

- 当前 1.0.7 仅允许 Microsoft 正版账号，不含离线档案入口/启动路径；隐私政策不得再写“离线档案属于当前版本”。
- 所有分发文件保持未签名标注；如将来完成签名，需重新构建、重算哈希并更新页面与 Release，不能只改文案。
- `privacy.html` 的生效日期应与实际版本或处理方式变更同步；账号、存储、网络、下载源或更新功能变化时更新该页。1.0.6 新增 Modrinth API/CDN 访问说明；1.0.7 更新了本地数据目录（跟随启动器安装/便携目录而非默认写入 C 盘用户目录）、旧数据迁移与自动内存说明。
- 不将 AppID 审核完成通知表述为微软对产品的官方认证或合作背书。

## 本地自检

无需安装依赖，直接用浏览器打开 `index.html` 和 `privacy.html`。建议检查：

- 页面加载全部 4 张图片：`assets/icon.png`、`home-greg.png`、`home-create.png`、`microsoft-sign-in.png`。
- 桌面与手机宽度下导航、标题、下载卡片、按钮不溢出。
- 所有本地链接、`mailto:` 与外部 GitHub 链接可用；稳定下载链接、校验文件与 Release 资产链接返回 200 且大小与页面一致。
- `privacy.html` 的生效日期、仅 Microsoft 账号、无离线档案、下载源/代理、Modrinth 访问、本地数据目录、迁移与更新器说明和 1.0.7 一致。
- 可用 `curl.exe -6` 直达 IPv6 主源核对；连接代理时也可用 `curl.exe -x http://127.0.0.1:7897` 复核 Pages 下载地址与 SHA-256；自签 frp 可用 `curl.exe -k` 核对。页面不要求访客使用代理。

## GitHub Actions

当前用 Pages 分支发布即可，不需要自定义 Actions 工作流；仓库的 `pages-build-deployment` 是 GitHub Pages 内置工作流。若以后改用 Actions 官方部署，需要具备 `workflow` 权限的凭据，并先验证新流程不会覆盖发布内容。
