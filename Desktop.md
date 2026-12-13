# Windows 与 Linux

桌面客户端用于远端 MSLX Daemon 管理，不在桌面客户端内部提供 Android 的本机开服引擎。安装方法见[下载与安装](https://github.com/WLudy1012/RolithaxLauncher/wiki/Installation)。

## Windows

原生客户端基于 .NET 10 与 WinUI 3，面向 Windows 10 1809 及以上的 x64 系统。离线安装包包含所需运行时。

### 窗口与外观

在「设置 → 外观」选择跟随系统、浅色或深色，以及云母、云母 Alt 或纯色背景。系统不支持云母时使用纯色，是否显示材质还受系统设置影响。应用使用 Per-Monitor V2 DPI 缩放，窄窗口会收拢导航栏。

### 自动更新

应用启动后自动检查最新正式版（Beta 不参与桌面端自动更新），也可在「设置 → 应用更新」手动检查。发现新版本时展示发布说明，确认后下载安装包并校验 SHA-256；校验通过后以静默参数运行安装程序并完成原地升级。更新元数据优先读取 GitHub，GitHub 不可达时回退 CNB（CNB Release 已镜像桌面安装包）；校验失败不会执行安装。

### 常用快捷键

| 快捷键 | 操作 |
| --- | --- |
| `Ctrl+1` 至 `Ctrl+5` | 切换主页面 |
| `Ctrl+F` | 聚焦服务器搜索或原始控制台筛选 |
| `F5` | 刷新概览或服务器列表 |
| `Ctrl+L` | 清空原始控制台当前显示，不删除服务器日志文件 |

### 连接与管理

可保存多个 Daemon，使用地址与 API Key 或粘贴配对原文连接。连接凭据使用当前 Windows 用户的 DPAPI 加密；旧 Compose 客户端配置可在连接管理中导入，带自定义证书指纹的旧连接需要重新配置。

服务器列表支持搜索和常用启停操作。实例控制台包括「面板」和「原始控制台」，文件与配置操作指向当前节点。资源安装需要 Daemon 扩展插件的资源 API。用户管理能力取决于当前账户的权限。

## Linux

Linux 使用 Compose Desktop。下载并解压完整归档后运行 `RolithaxLauncher/bin/RolithaxLauncher`，不需要自行寻找配套 Java。

常用功能包括多节点切换、实例搜索与启停、控制台日志与命令、文件上传下载、文本配置编辑、资源与用户管理。控制台支持 Enter 发送命令、上下键浏览命令历史。

启动后会自动检查最新正式版并下载、校验 Linux 归档到用户下载目录，提示解压替换；运行中的安装目录不会被自动覆盖。

凭据使用 GNOME Keyring 后端保存。系统密钥库不可用时，应用会报告保存错误；先检查当前桌面会话和密钥库是否可用，不要把密钥改存为普通明文文件。

自签 HTTPS 连接需要填写可信的 SHA-256 证书指纹。不同发行版的桌面与密钥库环境有差异，发行版真机兼容性应以实际测试为准。

依据：[Windows v1.9.2 说明](https://github.com/WLudy1012/RolithaxLauncher/blob/v1.9.2/windows/README.md)、[Linux v1.9.2 说明](https://github.com/WLudy1012/RolithaxLauncher/blob/v1.9.2/desktop/README.md)。
