# HarmonyOS NEXT

鸿蒙端采用原生 ArkTS 工程，面向远端 MSLX Daemon。**当前不是已经完成安装和真机验收的正式 HAP 发布。**

## 已实现的源码范围

- 保存、切换多个 Daemon，搜索实例与查看详情。
- 启动、停止和重启实例。
- 查看控制台日志与发送命令。
- 浏览目录、编辑文本、通过系统选择器上传下载文件。

当前文件编辑限制为 512 KiB，上传和下载上限为 1 GiB。控制台使用 SignalR JSON 长轮询，Daemon 需要允许该传输方式。

连接使用 API Key 与系统信任的 HTTPS 证书，凭据由 Asset Store Kit 管理。客户端不会把管理请求自动重定向到另一个地址。

## 平台要求

| 项目 | 当前配置 |
| --- | --- |
| 目标 SDK | HarmonyOS 5.1.0 / API 18 |
| 最低兼容 | API 12 |
| 架构 | ARM64 |
| 原生共享部分 | Kuikly Kotlin/Native 领域模型与解码逻辑 |

标准 Kotlin Multiplatform 不直接提供此项目所需的 HarmonyOS 目标，因此鸿蒙端有独立工具链，不能直接照搬 Android 的构建步骤。

## 已验证与待验证

已验证的范围包括使用 OpenHarmony API 18 SDK 链接 ARM64 领域库与 N-API 桥、资源编译、部分静态检查和模拟接口流程。

仍需使用华为完整 SDK 构建 HAP、配置本地签名、安装到设备并联调。原生桥接 CI 通过，不代表完整应用已在手机上通过验收。

构建步骤和工具链更新以[鸿蒙工程说明](https://github.com/WLudy1012/RolithaxLauncher/blob/v1.8.3/harmony/README.md)为准；常规使用者可先选择已发布的 Android、Windows 或 Linux 客户端。
