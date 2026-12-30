这是「机械动力齿轮盛宴 / Create: Delight Remake」的服务器镜像目录。

请把以下文件放到本目录（可用 RDP 或 WinSCP/SFTP 上传）：

1. 同版本的整合包 zip（必须保持文件名一致）：
   Client-Create-Delight-Remake-v0.5.0.17.zip

2. 该 zip 里 overrides/ 文件夹的「内容」（不是 overrides 这一层目录）：
   config/  defaultconfigs/  mods/（如有）  resourcepacks/ 等
   也就是把 overrides 下的目录直接放到本目录，和整合包 zip 同级。

模组 jar 的路径是 mods/<文件名>.jar。
启动器默认只会在 CurseForge CDN 下载失败/过慢/校验失败时回退到这里。
升级整合包时，请同时替换 zip、overrides 解压后的文件，并更新上一级目录的 current.json。
