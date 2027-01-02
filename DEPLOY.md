# 发布到 GitHub Pages 与固定公网更新源

这个目录是一套可公开访问的静态网站，不需要 Node、构建命令、数据库或后端。页面不包含 JavaScript、Cookie 或第三方嵌入。

## 当前发布位置（2027-01-03）

- 仓库：<https://github.com/or1etap/skyloom-launcher>（Public）
- Pages 地址：<https://or1etap.github.io/skyloom-launcher/>
- 隐私政策：<https://or1etap.github.io/skyloom-launcher/privacy.html>
- 当前版本：**1.0.14**（正式版，未签名，仅 Microsoft 正版账号、无离线模式）
- Release：<https://github.com/or1etap/skyloom-launcher/releases/tag/v1.0.14>（非预发布）
- 发布方式：仓库 `main` 分支根目录，GitHub Pages Source = Deploy from a branch / `main` / `/ (root)`（legacy）
- 本目录中的 `index.html`、`privacy.html`、`styles.css`、`assets/`、`downloads/`、`index.json`、`servers/`、`update.json`、`README.md`、`DEPLOY.md` 对应仓库根目录；`.nojekyll` 也一并上传。不要把 `github-pages/` 文件夹本身放成仓库根目录下的子目录。

## 固定公网地址

| 用途 | 地址 | 说明 |
| --- | --- | --- |
| 1.0.2+ 默认更新源（服务器 IPv6 主源） | `http://[2409:8a02:2469:60e0:4ba1:2726:58e9:3dec]:18080/launcher/update.json` | 文件为服务器 `www/launcher/` 下的静态清单 |
| TCP 备用更新源 | `http://103.40.14.99:64611/launcher/update.json` | MC5173 节点6的 TCP 隧道，本机 `127.0.0.1:18080` → 远端 `64611` |
| GitHub Pages 兜底更新源 | `https://or1etap.github.io/skyloom-launcher/update.json` | 同时是 GitHub Release 的固定分发入口 |
| GitHub Pages 固定安装包 | `https://or1etap.github.io/skyloom-launcher/downloads/Skyloom-win-x64-setup.exe` | 1.0.14 的稳定别名，可按 `update.json` 核对 |
| GitHub Pages 固定便携版 | `https://or1etap.github.io/skyloom-launcher/downloads/Skyloom-win-x64-portable.exe` | 1.0.14 的稳定别名 |
| 服务器 IPv6 固定安装包 | `http://[2409:8a02:2469:60e0:4ba1:2726:58e9:3dec]:18080/launcher/downloads/Skyloom-win-x64-setup.exe` | 服务器主清单的 `url` |
| TCP 固定安装包 | `http://103.40.14.99:64611/launcher/downloads/Skyloom-win-x64-setup.exe` | 服务器主清单的第一备用镜像 |
| SHA-256 校验清单 | 各地址下的 `launcher/downloads/SHA256SUMS.txt` 或 Pages 的 `downloads/SHA256SUMS.txt` | 稳定别名，当前为 1.0.14 |

历史备注：1.0.7 及更早版本曾使用 SakuraFrp 自签入口（其中 1.0.2 的备用域名写错为不可达地址）；这些入口均已停用，只在旧版发布记录和配置迁移识别中保留。1.0.8 起的客户端与公开清单使用 TCP `103.40.14.99:64611` 与 IPv6，不要把旧域名写进当前说明。`files.or1etap.cn` 的自定义 HTTP 域名因机房备案/白名单限制未启用。1.0.9 进一步清除了默认自签证书白名单与设置页旧域名来源识别中的 SakuraFrp 残留，但它给游戏传递的 `-Djdk.net.hosts.file` 会让 JDK 跳过真实 DNS，导致服务器和 Microsoft 服务解析失败，已由 1.0.10 紧急移除。

## 下载源与索引策略（1.0.14）

- 1.0.14 彻底静态化「蓝色大肥鱼」：删除全局 `BlueFishAmbience` 深海氛围层及气泡、浮游光点、光晕、光柱、涟漪环，首页蓝鱼只保留静态背景，标题栏、侧栏与外观页蓝鱼主题移除全部光效、波纹、循环动画与鼠标追光；默认「苍穹暖金」原有动效与节日特效独立开关保留，同时保留 1.0.12 的外观页主题真实界面预览、1.0.11 的每整合包 `servers.dat` 拉取与总开关，以及 1.0.10 本地 Happy Eyeballs 中继等全部功能。1.0.13 从未正式发布并已撤回。
- Minecraft 本体文件在自动模式下优先请求 `https://us-west-01.mc-mirror.com`，失败回退官方源；BMCLAPI/custom/official 旧模式保留。
- 远程服务器索引按固定顺序尝试：服务器 IPv6 `index.json` → `http://103.40.14.99:64611/index.json` → `https://or1etap.github.io/skyloom-launcher/index.json`。某个来源失败、超时或返回无效 JSON 时切换下一个，全部失败才回退上次成功缓存或内置索引；每整合包独立的 `servers.dat` 与 Xaero 地图基线受服务器页「拉取地图与服务器列表」开关统一控制。
- **GitHub 回退已部署**：Pages 同时发布根目录 `index.json`、`servers/` 静态资源树（Greg Odyssey、Create: Gear Feast、Create: Slow Living）以及 `downloads/` 更新文件；第三级 github 回退可实际返回有效索引与素材。
- 自更新安装器在旧卸载器运行前快照安装根中的用户文件，安装后恢复；新版卸载器只删除启动器自身文件。1.0.10 安装器仍不包含代码签名。
- 1.0.10 更新器以 `/S --updated --force-run` 启动安装器，并显式传递 `SKYLOOM_UPDATE_DATA_DIR` 与 `SKYLOOM_UPDATE_INSTALL_DIR`。安装完成后安装器会重新打开启动器（便携版不执行自更新）。
- 1.0.11 保留 1.0.10 彻底移除 `-Djdk.net.hosts.file` 的连接修复：启动游戏前备份实例 `servers.dat` 并仅把指向 `mc.or1etap.cn` 的条目临时改为本地 Happy Eyeballs 中继；退出后恢复列表，运行期间玩家新增的服务器予以保留，异常退出遗留的备份在下次启动时恢复。不修改 JVM hosts、系统 hosts、路由或网卡优先级。保留 Minecraft 原版资源完整性审计与自动修复、全局/实例手动内存开关与 Java 版本候选选择、随启动器放置的 `data` 目录与旧 AppData 自管数据首次迁移、Xaero 地图基线补齐和更新后自动重开；新增每整合包 `servers.dat` 拉取与总开关、外观页与蓝色大肥鱼主题、按日期自动切换的节日特效。

### 多源更新清单与旧版兼容

- `release/server-public/launcher/update.json`（部署到服务器 `www/launcher/update.json`，也保存在 `release/update.json`、`release/public/update.json`）：`url` 指向服务器 IPv6 固定安装包，`mirrors` 顺序为 **TCP 文件服务 → GitHub Pages**。
- `github-pages/update.json`：`url` 指向 GitHub Pages 固定安装包，`mirrors` 顺序为 **服务器 IPv6 → TCP 文件服务**。1.0.1 更新器只识别单个 `url`，它默认检查 Pages 清单；让 Pages 清单指向 Pages 自身，可保证低版本用户仍能发现并升级到 1.0.14。
- 两份清单的 `version`、`size`、`sha256` 必须一致；仅主下载地址与镜像排列按上述发布位置设计。不要把 Pages 的 `update.json` 覆盖成服务器地址。
- 1.0.14 检查更新时按来源顺序尝试服务器 IPv6 → TCP 文件服务 → GitHub Pages；下载安装包时依次尝试清单 `url` 和 `mirrors`，每源校验大小与 SHA-256，全部失败时清空待安装状态且不启动安装器。

## 当前发布边界

| 版本 | 通道与功能边界 | 分发位置 |
| --- | --- | --- |
| `1.0.14` | 当前正式版；彻底静态化「蓝色大肥鱼」——删除全局氛围层（气泡/浮游光点/光晕/光柱/涟漪）、首页光效与涟漪、标题栏/侧栏循环动画、外观页追光/扫光/悬停缩放，仅保留静态背景与一次性入场；默认主题动效与节日特效开关保留，同时保留 1.0.12 的外观页主题真实预览、1.0.11 的每整合包 `servers.dat` 拉取与服务器页总开关、1.0.10 无 JVM hosts 参数的本地回环 Happy Eyeballs 中继、原版资源完整性审计与自动修复、内存/Java 选择、更新后自动重开、Xaero 公共地图基线、TCP 文件服务备用与三源更新；仅 Microsoft 正版账号，无离线档案入口/启动路径；未签名 | GitHub Latest <https://github.com/or1etap/skyloom-launcher/releases/tag/v1.0.14>；服务器 IPv6 固定源；`103.40.14.99:64611` 备用；GitHub Pages `downloads/` 与 `update.json` |
| 已撤回 `1.0.13` | 仍未移除蓝鱼全局气泡与局部循环动画，从未正式发布，草稿 Release 已删除，由 1.0.14 取代 | — |
| 历史 `1.0.12` | 1.0.12 修复蓝鱼页面缩放/呼吸抖动、新增两套主题真实界面预览与独立节日动效开关；仍残留全局环境光晕/光柱/涟漪环透明度动画导致整窗呼吸，已由 1.0.14 取代 | GitHub Release `v1.0.12` |
| 历史 `1.0.11` | 每整合包 `servers.dat` 拉取与服务器页总开关（统一控制地图基线与服务器列表）、外观页与 DeepSeek「蓝色大肥鱼」主题、按日期自动切换的节日特效、服务器页右上角「检查更新」并移除无用的切换实例按钮；已由 1.0.14 取代 | GitHub Release `v1.0.11` |
| 历史 `1.0.10` | 连接紧急修复：彻底移除导致游戏 JVM 跳过真实 DNS 的 `-Djdk.net.hosts.file`，改为在游戏运行期间临时重定向实例 `servers.dat` 中 `mc.or1etap.cn` 条目到本地 Happy Eyeballs 中继并自动恢复；已由 1.0.11 取代 | GitHub Release `v1.0.10` |
| 历史 `1.0.9` | 移除 Happy Eyeballs Java agent，改为启动器主进程本地 TCP 中继；新增 Minecraft 原版资源完整性审计与自动修复；恢复手动内存开关与 Java 版本候选选择；但 `-Djdk.net.hosts.file` 导致 JDK 跳过真实 DNS，无法解析服务器与 Microsoft 服务，已由 1.0.10 取代 | GitHub Release `v1.0.9` |
| 历史 `1.0.8` | 更新后自动重开、Happy Eyeballs Java agent、Xaero 公共地图基线、TCP 文件服务备用；该版本的 Java agent 在真实游戏连接时可能引发 `0xC0000374` 堆损坏，已由 1.0.9 取代 | GitHub Release `v1.0.8` |
| 历史 `1.0.7` | 启动内存每次按物理/可用内存自动选择（旧手动内存值被忽略）；数据目录跟随启动器安装目录/便携版目录，不再默认写 C 盘，旧版自管数据首次运行迁移并前后校验；保留 1.0.6 的 Modrinth 整合包同步与 Create: Slow Living、实例保护、mc-mirror 优先、三源索引与启动快显；仅 Microsoft 正版账号，无离线档案入口/启动路径；未签名 | GitHub Release `v1.0.7`；历史 `frp-add.com:64611` 来源 |
| 历史 `1.0.6` | 新增 Modrinth 整合包同步与 Create: Slow Living 上架；已由 1.0.7 取代 | GitHub Release `v1.0.6` |
| 历史 `1.0.5` | 修复安装目录或卸载注册缺失时自更新误报备份失败，并保留实例保护；已由 1.0.6 取代 | GitHub Release `v1.0.5` |
| 历史 `1.0.4` | 修复安装器更新清空实例、mc-mirror 优先、三源索引与启动快显；但安装目录或卸载注册信息缺失时自更新会误报数据备份失败，已由 1.0.5 取代 | GitHub Release `v1.0.4` |
| 历史 `1.0.3` | 修正 frp 备用源为 `frp-add.com:64611`，但安装器仍会在更新时递归清空安装根；已由 1.0.4 取代 | GitHub Release `v1.0.3` |
| 历史 `1.0.2` | 引入多源自更新，但内置 frp 备用域名为不可达的 `frp-rug.com` | GitHub Release `v1.0.2` |
| 历史 `1.0.1` / `1.0.0` | 仅 Microsoft 正版账号、无离线；旧更新源 | 旧 GitHub Release |
| 历史 `0.3.0-appid-review.1` / `0.2.1` 及更早 | 审核版预发布或含可选离线档案的公开版；已取代 | 旧渠道/本地备份，不作为当前下载 |

主页和隐私政策必须保持与当前 1.0.14 包一致：**Microsoft-only、无离线、未签名**。不得把正式版描述为已签名或微软官方背书。

## 1.0.14 发布资产

| 文件 | 字节 | SHA-256 |
| --- | ---: | --- |
| `Skyloom-win-x64-setup.exe` / `Skyloom-1.0.14-win-x64-setup.exe` | 91,476,846 | `890012c50d20b524afdcf4da8129ea468ea119a0076be7e8007bd898b6eb8609` |
| `Skyloom-win-x64-portable.exe` / `Skyloom-1.0.14-win-x64-portable.exe` | 83,206,340 | `0b2bacf87f1ea8cc32b44293b6bb56a08ede1c2891871d82991f1a056e7f67e0` |

- GitHub Release 保留版本化归档；`main` 分支的 `downloads/` 保存稳定别名的同内容副本；服务器 `www/launcher/downloads/` 保存同一组稳定别名。
- 生成命令（PowerShell 中先将 Node 所在目录加入 `PATH`）：`node tools/build-official.mjs`、`node tools/prepare-public-release.mjs`。后者生成 `release/public/`、`release/server-public/launcher/` 并同步 `github-pages/downloads/` 与 `github-pages/update.json`。
- 服务器更新只增量同步 `release/server-public/launcher/` 到共享 `\\WIN-ET41IUBRA1O\SkyloomServer\www\launcher`，不覆盖网站根的其他内容。
- GitHub Release 附件包含：版本化 setup/portable、稳定别名 setup/portable、版本化与稳定 `SHA256SUMS.txt`、`update.json`、`update-1.0.14.json`，共 8 个；GitHub Release 上的 `update.json` / `update-1.0.14.json` 使用服务器主清单（与 Pages 的兜底清单不同但版本/大小/哈希一致）。
- 发布使用 GitHub CLI 或 HTTPS 凭据；不要把访问令牌写入远程地址、静态文件或文档。

## 发布页面与固定更新源

1. 修改本目录的页面和文档，完成本地自检。
2. 将改动同步到 `or1etap/skyloom-launcher` 的 `main` 分支根目录（Git 推送或 GitHub API 均可）。不要把改动上传成根目录下的 `github-pages/` 子目录。
3. 等待仓库的 `pages-build-deployment` 完成，然后核对主页、隐私政策和下载地址。
4. 回到服务器共享目录核对 `www/launcher/` 增量文件已到位；只更新该子目录。
5. 线上核对固定地址：服务器 IPv6、TCP `103.40.14.99:64611` 与 Pages 的 `update.json` 均可下载且版本/大小/哈希一致；Pages `update.json` 的 `url` 必须仍指向 Pages 自身（旧版兼容），服务器 `update.json` 的 `url` 指向 IPv6 主源。

## Release 说明维护

- 正式发布使用稳定标签（当前 `v1.0.14`）和非预发布 Release；正文、安装包、便携版、校验文件、`update-1.0.14.json` 与 `update.json` 随同发布。版本化归档、稳定别名和 Pages/服务器静态文件必须同版本、同大小、同哈希。
- 后续版本使用新标签与新资产名，不覆盖旧版本的版本化安装包、校验值或更新元数据；旧版仍可作为回退。稳定别名 `downloads/` 和 `update.json` 只服务当前正式版。
- Release notes 必须写明版本号、Microsoft-only/无离线边界、未签名状态、系统与联网要求、SHA-256 和使用风险；不能写“已签名”“微软官方认证/合作”等无依据表述。
- 修改任一更新清单后，同步更新 GitHub Release 的 `update.json` / `update-<版本>.json` 附件与服务器 `launcher/update.json`，避免归档资产、固定 feed 和下载地址不一致；Pages 清单为旧版兼容保留自己的 `url`。

## 合规与文案检查

- 当前 1.0.14 仅允许 Microsoft 正版账号，不含离线档案入口/启动路径；隐私政策不得再写“离线档案属于当前版本”。
- 所有分发文件保持未签名标注；如将来完成签名，需重新构建、重算哈希并更新页面与 Release，不能只改文案。
- `privacy.html` 的生效日期应与实际版本或处理方式变更同步；账号、存储、网络、下载源或更新功能变化时更新该页。1.0.14 的当前版本说明与功能描述（外观预览与缩放修复、独立节日动效开关、每整合包 `servers.dat` 拉取与开关、外观页与主题、节日特效、本地 TCP 中继、原版资源修复、手动内存/Java 选择、自动重开、Xaero 基线、TCP 文件服务）。
- 不将 AppID 审核完成通知表述为微软对产品的官方认证或合作背书。

## 本地自检

无需安装依赖，直接用浏览器打开 `index.html` 和 `privacy.html`。建议检查：

- 页面加载全部 4 张图片：`assets/icon.png`、`home-greg.png`、`home-create.png`、`microsoft-sign-in.png`。
- 桌面与手机宽度下导航、标题、下载卡片、按钮不溢出。
- 所有本地链接、`mailto:` 与外部 GitHub 链接可用；稳定下载链接、校验文件与 Release 资产链接返回 200 且大小与页面一致。
- `privacy.html` 的生效日期、仅 Microsoft 账号、无离线档案、下载源/代理、Modrinth 访问、本地数据目录、迁移与更新器说明和 1.0.14 一致。
- Pages 的 `index.json` 包含 `servers/greg-odyssey/xaero-map/` 引用；`servers/greg-odyssey/xaero-map/manifest.json` 为 35 文件 / 676,056 字节。
- 可用 `curl.exe -6` 直达 IPv6 主源核对；TCP 可直接用 `curl.exe` 核对；连接代理时可用 `curl.exe -x http://127.0.0.1:7897` 复核 Pages 下载地址与 SHA-256。页面不要求访客使用代理。

## GitHub Actions

当前用 Pages 分支发布即可，不需要自定义 Actions 工作流；仓库的 `pages-build-deployment` 是 GitHub Pages 内置工作流。若以后改用 Actions 官方部署，需要具备 `workflow` 权限的凭据，并先验证新流程不会覆盖发布内容。
