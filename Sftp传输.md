支持在本地通过原生sftp连接目标主机，使用全部sftp功能，若需使用此功能，本地需具备 `openssh` 环境，且sftp支持 `-J` 参数，一般此条件为 `openssh >= 8.0` ，同时本地需要Supershell生成的私钥 `id_rsa` ，参阅 [控制端私钥和公钥](https://github.com/tdragon6/Supershell/wiki/Docker挂载#控制端私钥和公钥) 。

sftp命令格式：

`sftp -J <VPS IP>:3232 <sessid>`

* `<VPS IP>`： 部署的VPS公网IP
* `3232`： rssh对外暴露的端口
* `<sessid>`： 客户端列表复制的会话id

![Sftp传输](https://jsd.onmicrosoft.cn/gh/tdragon6/Supershell-oss@main/wiki/sftp-local/sftp-local.png)