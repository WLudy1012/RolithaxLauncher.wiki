# 快速开始

先选择使用方式：已有运行 MSLX Daemon 的电脑或主机，就连接远端；希望用手机本身运行 Minecraft Java 服务端，就选择 Android 本机开服。

## 连接已有的 Daemon

1. 从[下载页](https://rolithax.wludy.xyz/download)安装对应客户端。
2. 在运行 Daemon 的主机上确认服务已启动，准备 Daemon 的访问地址与 API Key。
3. Android 打开「连接」，添加 Daemon，填写地址和密钥。地址示例：`https://daemon.example.com:8443`，应替换为自己的实际地址。
4. 连接成功后进入实例列表，选中实例再打开控制台、文件或配置。

Daemon 的管理 API 地址与玩家连接 Minecraft 的地址是两回事。不要把 Minecraft 游戏端口直接填进 Daemon 地址。手机访问电脑时，也不能用 `localhost` 代替电脑的地址。

安装配套插件后，可以使用二维码配对；详见[连接与配对](https://github.com/WLudy1012/RolithaxLauncher/wiki/Connections)。

## 在 Android 上开服

1. 安装 APK，阅读首次启动时的说明。
2. 在「概览」或「实例」中新建实例，目标选「本机」。
3. 选择核心、Minecraft 版本和匹配的 Java 运行时，填写内存与存储设置。
4. 首次需要的运行时会按需下载。下载完成并通过校验后，再启动实例。
5. 按界面提示阅读并处理 EULA，然后观察控制台的启动结果。

先确认实例能完整启动，再添加模组或插件，便于定位配置问题。不要把设备全部内存都分给 Java。

停止后无法立即再启动，可能是基线引擎的限制，见[引擎选择](https://github.com/WLudy1012/RolithaxLauncher/wiki/Android-Hosting#选择运行引擎)。

## 成功之后

- 多台服务器：[实例与文件管理](https://github.com/WLudy1012/RolithaxLauncher/wiki/Server-Management)。
- 安装资源：[资源中心](https://github.com/WLudy1012/RolithaxLauncher/wiki/Resource-Center)。
- 换手机前：[备份与安全](https://github.com/WLudy1012/RolithaxLauncher/wiki/Backup-and-Security)。
- 连接失败：[常见问题与排查](https://github.com/WLudy1012/RolithaxLauncher/wiki/Troubleshooting)。

依据：[v1.8.6 使用说明](https://github.com/WLudy1012/RolithaxLauncher/blob/v1.8.6/README.md)。
