# 发布到 GitHub Pages

这个目录本身就是一套可公开访问的静态网站，不需要 Node、构建命令、数据库或后端。页面不包含 JavaScript、Cookie 或第三方嵌入。

## 发布前必须替换

在 `index.html` 和 `README.md` 中搜索 `YOUR_GITHUB_USERNAME`，替换成实际的 GitHub 用户名或组织名。当前占位链接假设：

- 仓库地址：`https://github.com/YOUR_GITHUB_USERNAME/skyloom-launcher`
- Pages 地址：`https://YOUR_GITHUB_USERNAME.github.io/skyloom-launcher/`
- 隐私政策地址：`https://YOUR_GITHUB_USERNAME.github.io/skyloom-launcher/privacy.html`
- 下载/审核包地址：`https://github.com/YOUR_GITHUB_USERNAME/skyloom-launcher/releases`

如果仓库不叫 `skyloom-launcher`，或者使用了自定义域名，同时替换这些链接。

## 最短发布步骤（推荐：独立仓库）

1. 在 GitHub 新建一个 **Public** 仓库，名称 `skyloom-launcher`（不要勾选自动创建 README）。审核页面必须能让未登录访客直接打开；私有仓库的 Pages 通常需要 Pro/Team/Enterprise 计划。
2. 把当前 `github-pages/` 目录里的**全部内容**上传到仓库根目录：`index.html`、`privacy.html`、`styles.css`、`assets/`、`README.md`、`DEPLOY.md`、`.nojekyll`。
   - 可以直接在 GitHub 网页上传，或使用 Git：
     ```powershell
     cd E:\csgo\我的世界启动器项目\github-pages
     git init
     git add .
     git commit -m "publish Skyloom Launcher site"
     git branch -M main
     git remote add origin https://github.com/<你的用户名>/skyloom-launcher.git
     git push -u origin main
     ```
3. 替换 `YOUR_GITHUB_USERNAME` 后提交并推送到 `main`。
4. 打开仓库 **Settings → Pages**：Source 选 **Deploy from a branch**，Branch 选 **main**，目录选 **/ (root)**，保存。
5. 等待 Pages 构建完成（通常几分钟），打开：
   - `https://<你的用户名>.github.io/skyloom-launcher/`
   - `https://<你的用户名>.github.io/skyloom-launcher/privacy.html`
6. 用**无痕窗口、未登录 GitHub、未挂代理/VPN**再分别打开一次主页和隐私页，确认审核方能在公网访问。

> 不要只把子目录放进现有仓库后直接指望 Pages 选择该子目录：GitHub Pages 的分支发布只接受仓库根目录或 `/docs`。若要并入已有仓库，请把本目录内容移动为根目录（或 `docs/index.html` 等），再按实际路径改链接，并在 Pages 里选择对应目录。

## 发布下载与审核包

1. 在 GitHub 仓库 **Releases → Draft a new release**，创建审核通过后要公开的版本标签（例如 `v1.1.0`），填写版本说明并上传 Windows 安装包。
2. 若公开页面只提供“联系获取审核包”，可不公开上传二进制；但 Release 页面仍应可访问并有简短说明。不要把含敏感信息、签名密钥或未移除离线启动的送审包误传。
3. 如果上传审核包，建议在 Release notes 中写明版本、支持的 Windows 版本、测试账号要求和 AppID 审核用途，并保留官方下载安全提示。
4. 用审核填表里的邮箱 `baijing040430@126.com` 接收审核请求，并在邮件中提供可直接下载的审核包、校验值（SHA-256）、安装/启动步骤和隐私政策链接。

## 送审合规检查（重要）

微软 AppID 审核表单明确不允许绕过认证或所有权检查。当前 0.2.0 源码仍保留离线账号启动路径（`src/main/launcher.ts` 中 `type === 'microsoft' ? ... : 'offline'`）；如果要把构建送审为“需要正版验证”，应先在公开/送审版本中移除或禁用离线启动，再让页面的功能与隐私表述和送审构建保持一致。页面目前在 Microsoft sign-in 一节的措辞限定为“Microsoft-account play”，并不声称应用没有离线模式；`privacy.html` 仍提到 local profiles，移除离线启动后请同步删去对应描述。

## 本地自检

无需安装依赖，可直接用浏览器打开 `index.html` 和 `privacy.html`。建议检查：

- 页面能加载全部 4 张图片（`assets/icon.png`、`home-greg.png`、`home-create.png`、`microsoft-sign-in.png`）。
- 桌面与手机宽度下导航、标题、按钮不溢出。
- 所有 `mailto:` 与本地链接可用；发布前 `YOUR_GITHUB_USERNAME` 已全部替换。
- `privacy.html` 的生效日期和功能描述与送审构建一致。

## 可选：用 GitHub Actions 发布

本方案用 Pages 分支发布即可，不需要 Actions。若以后希望每次推送自动发布，可改用 `actions/configure-pages` + `actions/upload-pages-artifact` + `actions/deploy-pages` 官方工作流，上传路径为仓库根目录；发布前同样先清除占位用户名。
