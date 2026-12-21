# statd-lite

这是一个内部自用项目仓库，仅保存节点端部署所需的安装脚本和 Linux 发布程序，不包含项目源代码。

## 安装

面板提供的安装命令会从本仓库读取 `install.sh`。脚本会根据 Linux 系统和 CPU 架构下载对应的节点端程序。

## 发布文件

GitHub Release 需要提供以下 Linux 文件：

- `xboard-node-linux-amd64`
- `xboard-node-linux-arm64`
- `xbctl-linux-amd64`
- `xbctl-linux-arm64`

节点端升级只会在管理员手动触发后执行。
