# 发布到 GitHub Pages 与固定公网更新源

这个目录是一套可公开访问的静态网站，不需要 Node、构建命令、数据库或后端。页面不包含 JavaScript、Cookie 或第三方嵌入。

## 当前发布位置（2026-12-30）

- 仓库：<https://github.com/or1etap/skyloom-launcher>（Public）
- Pages 地址：<https://or1etap.github.io/skyloom-launcher/>
- 隐私政策：<https://or1etap.github.io/skyloom-launcher/privacy.html>
- 当前版本：**1.0.3**（正式版，未签名，仅 Microsoft 正版账号、无离线模式）
- Release：<https://github.com/or1etap/skyloom-launcher/releases/tag/v1.0.3>（非预发布）
- 发布方式：仓库 `main` 分支根目录，GitHub Pages Source = Deploy from a branch / `main` / `/ (root)`（legacy）
- 本目录中的 `index.html`、`privacy.html`、`styles.css`、`assets/`、`downloads/`、`update.json`、`README.md`、`DEPLOY.md` 对应仓库根目录；`.nojekyll` 也一并上传。不要把 `github-pages/` 文件夹本身放成仓库根目录下的子目录。

## 固定公网地址

| 用途 | 地址 | 说明 |
| --- | --- | --- |
| 1.0.2+ 默认更新源（服务器 IPv6 主源） | `http://[2409:8a02:2469:60e0:4ba1:2726:58e9:3dec]:18080/launcher/update.json` | 文件为服务器 `www/launcher/` 下的静态清单；2026-12-29 实测 HTTP 200 |
| frp 备用更新源 | `https://frp-add.com:64611/launcher/update.json` | 服务器实际 frp 地址（SakuraFrp 自签 HTTPS，域名在客户端旧隧道兼容白名单内）；2026-12-30 实测 HTTP 200。`frp-rug.com` 是错误地址，1.0.0–1.0.2 的旧清单曾引用，1.0.3 已修正 |
| GitHub Pages 兜底更新源 / 1.0.1 默认更新源 | `https://or1etap.github.io/skyloom-launcher/update.json` | 同时是 GitHub Release 的固定分发入口 |
| GitHub Pages 固定安装包 | `https://or1etap.github.io/skyloom-launcher/downloads/Skyloom-win-x64-setup.exe` | 1.0.3 的稳定别名，可按 `update.json` 核对 |
| GitHub Pages 固定便携版 | `https://or1etap.github.io/skyloom-launcher/downloads/Skyloom-win-x64-portable.exe` | 1.0.3 的稳定别名 |
| 服务器 IPv6 固定安装包 | `http://[2409:8a02:2469:60e0:4ba1:2726:58e9:3dec]:18080/launcher/downloads/Skyloom-win-x64-setup.exe` | 服务器主清单的 `url` |
| frp 固定安装包 | `https://frp-add.com:64611/launcher/downloads/Skyloom-win-x64-setup.exe` | 服务器主清单的第一备用镜像；实测支持 Range 与完整下载 |
| SHA-256 校验清单 | 各地址下的 `launcher/downloads/SHA256SUMS.txt` 或 Pages 的 `downloads/SHA256SUMS.txt` | 稳定别名，当前为 1.0.3 |

### 多源清单与旧版兼容

- `release/server-public/launcher/update.json`（部署到服务器 `www/launcher/update.json`，也保存在 `release/update.json`、`release/public/update.json`）：`url` 指向服务器 IPv6 固定安装包，`mirrors` 顺序为 **frp-add → GitHub Pages**。
- `github-pages/update.json`：`url` 指向 GitHub Pages 固定安装包，`mirrors` 顺序为 **服务器 IPv6 → frp-add**。1.0.1 更新器只识别单个 `url`，它默认检查 Pages 清单；让 Pages 清单指向 Pages 自身，可保证低版本用户仍能发现并升级到 1.0.3。升级到 1.0.2+ 后，旧 Pages 默认更新源会迁移到服务器 IPv6 主源。
- 两份清单的 `version`、`size`、`sha256` 必须一致；仅主下载地址与镜像排列按上述发布位置设计。不要把 Pages 的 `update.json` 覆盖成服务器地址，否则会破坏旧版的升级兼容性。
- 1.0.3 检查更新时按来源顺序尝试：服务器 IPv6（8 秒超时）→ frp-add（8 秒超时）→ GitHub Pages（8 秒超时）。主源返回旧版本也会继续检查后续来源；只有所有来源都失败才报“所有更新源均不可用”。
- 下载安装包时依次尝试清单 `url` 和 `mirrors`；每源校验大小与 SHA-256，失败删除 `.part` 并尝试下一镜像。全部失败时清空待安装状态，不启动安装器；已安装版本保持不变并可重试。
- 更新器不会在未校验成功时执行安装；正常流程是下载到 `userData/updates/*.part` → 校验 → 重命名为最终安装器 → 触发安装并退出，由 NSIS `/S` 完成覆盖安装。

## 当前发布边界

| 版本 | 通道与功能边界 | 分发位置 |
| --- | --- | --- |
| `1.0.3` | 当前正式版；仅 Microsoft 正版账号，无离线档案入口/启动路径；修正 frp 备用源为 `frp-add.com:64611`，保留 Minecraft 自动下载源、系统/手动代理、自更新多源检查与下载回退；未签名 | GitHub Latest <https://github.com/or1etap/skyloom-launcher/releases/tag/v1.0.3>；服务器 IPv6 固定源；`frp-add.com:64611` 备用；GitHub Pages `downloads/` 与 `update.json` |
| 历史 `1.0.2` | 上一正式版；Microsoft-only、无离线；引入多源自更新，但内置 frp 备用域名为不可达的 `frp-rug.com`；已由 1.0.3 取代 | GitHub Release `v1.0.2`；Pages 清单可发现 1.0.3 |
| 历史 `1.0.1` | 上一正式版；仅 Microsoft 正版账号、无离线；默认更新源为 GitHub Pages | GitHub Release `v1.0.1`；Pages 清单可发现 1.0.3 |
| 历史 `1.0.0` | 仅 Microsoft 正版账号、无离线；默认更新源为空 | 旧 GitHub Release，仅作回退/历史记录 |
| 历史 `0.3.0-appid-review.1` | 审核版预发布，已被正式版取代 | 旧 GitHub 预发布，仅作历史记录 |
| 历史 `0.2.1` 及更早 | 公开版，含可选离线档案；已被正式版取代 | 旧渠道/本地备份，不作为当前下载 |

主页和隐私政策必须保持与当前 1.0.3 包一致：**Microsoft-only、无离线、未签名**。不得把 `0.2.1` 当作当前正式版，也不得把正式版描述为已签名或微软官方背书。

## 1.0.3 发布资产

| 文件 | 字节 | SHA-256 |
| --- | ---: | --- |
| `Skyloom-win-x64-setup.exe` / `Skyloom-1.0.3-win-x64-setup.exe` | 90,712,098 | `7278482eee6d380fdbad211027c23627714d94fac1eddb54b1e8cbc3cf3c93a6` |
| `Skyloom-win-x64-portable.exe` / `Skyloom-1.0.3-win-x64-portable.exe` | 82,450,895 | `13b90c3e168b4b3a05bf4a5d76a4b6b7cb351cd1e86dac8d92934a7fb02bae1d` |

- GitHub Release 保留版本化归档；`main` 分支的 `downloads/` 保存稳定别名的同内容副本；服务器 `www/launcher/downloads/` 保存同一组稳定别名。
- 生成命令（PowerShell 中先将 Node 所在目录加入 `PATH`）：`node tools/build-official.mjs`、`node tools/prepare-public-release.mjs`。后者生成 `release/public/`、`release/server-public/launcher/` 并同步 `github-pages/downloads/` 与 `github-pages/update.json`。
- 服务器更新只增量同步 `release/server-public/launcher/` 到共享 `\\WIN-ET41IUBRA1O\SkyloomServer\www\launcher`，不覆盖网站根的其他内容。
- GitHub Release 附件应包含：版本化 setup/portable、稳定别名 setup/portable、版本化与稳定 `SHA256SUMS.txt`、`update.json`、`update-1.0.3.json`，共 8 个；GitHub Release 上的 `update.json` / `update-1.0.3.json` 使用服务器主清单（与 Pages 的兜底清单不同但版本/大小/哈希一致）。
- 发布使用 GitHub CLI/仓库权限或 HTTPS 临时凭据即可；不要把访问令牌写入远程地址、静态文件或文档；临时密钥用后即撤销并删除本地私钥。

## 发布页面与固定更新源

1. 修改本目录的页面和文档，完成下面的本地自检。
2. 将改动同步到 `or1etap/skyloom-launcher` 的 `main` 分支根目录（Git 推送或 GitHub API 均可）。不要把改动上传成根目录下的 `github-pages/` 子目录。
3. 等待仓库的 `pages-build-deployment` 完成，然后打开主页和隐私政策逐项核对：
   - 桌面和手机宽度下导航、标题、卡片、按钮不溢出；
   - 主页只展示当前 `1.0.3` 的安装包与便携版；按钮指向稳定 `downloads/` 地址，Release notes 指向 `v1.0.3`，校验文件可下载；
   - 页面明确标注未签名、仅 Microsoft 正版账号、无离线模式，并链接到 `v1.0.3` 的 Release notes、完整校验文件与隐私政策；
   - 不再出现旧的 `0.2.1` 公开版/`0.3.0-appid-review.1` 审核版双通道介绍、旧预发布链接或 `/releases/latest` 旧说明；
   - `privacy.html` 与 1.0.3 的账号、存储、网络、下载源、代理与更新器说明一致。
4. 回到服务器共享目录核对 `www/launcher/` 增量文件已到位；只更新该子目录。
5. 线上核对固定地址：服务器 IPv6、frp-add 与 Pages 的 `update.json` 均可下载且版本/大小/哈希一致；Pages `update.json` 的 `url` 必须仍指向 Pages 自身（旧版兼容），服务器 `update.json` 的 `url` 指向 IPv6 主源。`frp-add` 为自签 HTTPS，可用 `curl.exe -k` 从命令行核验其内容与字节哈希。

## Release 说明维护

- 正式发布使用稳定标签（当前 `v1.0.3`）和非预发布 Release；正文、安装包、便携版、校验文件、`update-1.0.3.json` 与 `update.json` 随同发布。版本化归档、稳定别名和 Pages/服务器静态文件必须同版本、同大小、同哈希。
- 后续版本使用新标签与新资产名，不覆盖旧版本的版本化安装包、校验值或更新元数据；旧版仍可作为回退。稳定别名 `downloads/` 和 `update.json` 只服务当前正式版。发布新版本时同步修改版本号、`tools/prepare-public-release.mjs` 中的镜像地址以及 `src/shared/update-config.ts` 中的版本化默认源。
- Release notes 必须写明版本号、Microsoft-only/无离线边界、未签名状态、系统与联网要求、SHA-256 和使用风险；不能写“已签名”“微软官方认证/合作”等无依据表述。
- 如果只更新站点文档而没有发新版，不要把站点 commit 写得像新安装包已发布；页面上的版本号必须与 Release 实际资产一致。
- 修改任一更新清单后，同步更新 GitHub Release 的 `update.json` / `update-<版本>.json` 附件与服务器 `launcher/update.json`，避免归档资产、固定 feed 和下载地址不一致；再次强调 Pages 清单为旧版兼容而保留自己的 `url`。

## 合规与文案检查

- 当前 1.0.3 仅允许 Microsoft 正版账号，不含离线档案入口/启动路径；隐私政策不得再写“离线档案属于当前版本”。
- 所有分发文件保持未签名标注；如将来完成签名，需重新构建、重算哈希并更新页面与 Release，不能只改文案。
- `privacy.html` 的生效日期应与实际版本或处理方式变更同步；账号、存储、网络、下载源或更新功能变化时更新该页。
- 不将 AppID 审核完成通知表述为微软对产品的官方认证或合作背书。

## 本地自检

无需安装依赖，直接用浏览器打开 `index.html` 和 `privacy.html`。建议检查：

- 页面加载全部 4 张图片：`assets/icon.png`、`home-greg.png`、`home-create.png`、`microsoft-sign-in.png`。
- 桌面与手机宽度下导航、标题、下载卡片、按钮不溢出。
- 所有本地链接、`mailto:` 与外部 GitHub 链接可用；稳定下载链接、校验文件与 Release 资产链接返回 200 且大小与页面一致。
- `privacy.html` 的生效日期、仅 Microsoft 账号、无离线档案、下载源/代理与更新器说明和 1.0.3 一致。
- 可用 `curl.exe -6` 直达 IPv6 主源核对；连接代理时也可用 `curl.exe -x http://127.0.0.1:7897` 复核 Pages 下载地址与 SHA-256；自签 frp 可用 `curl.exe -k` 核对。页面不要求访客使用代理。
- 不要把“校验失败/断网/安装器启动失败”当成成功回退；当前版本删除 .part、保持当前版本并可重试，只有在网络恢复且清单/摘要合法时才继续。完整更新重启链路在满足条件的测试机上单独验证并记录，不用只读下载测试替代。

## GitHub Actions

当前用 Pages 分支发布即可，不需要自定义 Actions 工作流；仓库的 `pages-build-deployment` 是 GitHub Pages 内置工作流。若以后改用 Actions 官方部署，需要具备 `workflow` 权限的凭据，并先验证新流程不会覆盖发布内容。
