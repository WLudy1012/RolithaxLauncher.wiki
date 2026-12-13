# Android 本机开服

本机开服由 Android 提供，不要求额外部署 MSLX Daemon，也不依赖 Termux 或 proot。Windows、Linux 与 HarmonyOS NEXT 客户端面向远端管理。

## 创建第一个实例

在「概览」或「实例」选择新建实例，将目标设为「本机」。依次选择核心、Minecraft 版本、Java 运行时和存储位置，填写内存等配置，完成创建后启动。

首次使用某个 Java 版本时需要下载运行时。Android JRE 来自项目自己的 `runtimes/android` 仓库目录，通过 CNB 镜像或 GitHub 获取，安装前校验摘要。不要把普通 Windows 或 Linux 的 JRE 解压到手机上代替。

Java 应按核心和模组的要求选择。应用提供 Java 8、17、21、25 等运行时，并在启动前检查版本要求；实际可选项与设备架构有关，不代表每个版本都有每种架构的包。

## 选择运行引擎

| 引擎 | 适合什么情况 | 需要注意 |
| --- | --- | --- |
| 基线：进程内 JVM | 先尝试开服，不准备授予 Shizuku 权限 | 同一个应用进程只能创建一个 JVM；停止后再次启动可能需要完全退出应用 |
| 增强：Shizuku | 需要多实例并发、原地重启或切换 Java 版本 | 需要可用的 Shizuku 与授权；未授权时会回退到基线 |

在本机开服设置中选择增强模式后，还要确认授权实际成功。仅打开开关不代表已经使用增强引擎。

## 实例文件在哪里

| 位置 | 路径 | 使用取舍 |
| --- | --- | --- |
| 应用私有目录 | `filesDir/rolithax/servers/<实例目录>` | 无需公共存储权限；通过应用内文件管理访问；卸载应用会删除这些数据 |
| 公共目录 | `/storage/emulated/0/Rolithax/servers/<实例目录>` | 方便外部文件管理器维护；Android 11+ 才提供此选项，并需要「所有文件访问」权限 |

`filesDir` 指 Android 为应用分配的内部目录，不是手机根目录下一个名为 `filesDir` 的文件夹。运行时始终放在应用私有目录中。

旧版使用的私有 `mslx` 与公共 `MSLX` 目录会尝试迁移到新目录。公共目录迁移需要相应授权，同名目标不会直接覆盖；升级前仍应先备份。

## 启停与联网

- 启动后在控制台确认核心已完成初始化。进程存在不等于服务端已经可用。
- 优先使用正常停止，让服务端保存世界；强制结束只用于正常停止无效的情况。
- 前台服务与常驻通知用于维持运行，系统省电策略仍可能影响后台进程。按设备实际情况检查后台限制。
- 先验证同一局域网的连接，再处理公网访问。Daemon 管理端口与 Minecraft 游戏端口分别配置。
- 调整核心、模组、存储位置或恢复数据前，先停止实例并备份。

出现 JVM 版本错误、停止后无法再启动或文件权限问题，见[排查指南](https://github.com/WLudy1012/RolithaxLauncher/wiki/Troubleshooting)。

依据：[v1.8.6 本机引擎说明](https://github.com/WLudy1012/RolithaxLauncher/blob/v1.8.6/develop/agent/local-server.md)、[存储实现](https://github.com/WLudy1012/RolithaxLauncher/blob/v1.8.6/app/src/main/java/com/wludy/rolithax/launcher/data/localengine/LocalStorage.kt)。
