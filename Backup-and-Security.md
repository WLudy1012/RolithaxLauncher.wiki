# 备份、迁移与安全

应用数据、服务器世界与远端主机的数据不一定在同一个地方。迁移前先确认哪些数据在手机本机，哪些由 Daemon 保存。

## Android 加密导出

1. 停止本机运行中的实例。
2. 在设置页选择「导出应用数据」。
3. 设置备份口令，当前至少 8 个字符。
4. 将归档保存到应用之外、不会随卸载一起删除的位置。
5. 在新安装的应用中选择「导入应用数据」，选中归档并输入口令。
6. 确认配置和实例文件可用后，再处理旧设备上的数据。

导出用于迁移 Daemon 配置与本机实例。它不会自动把远端 Daemon 主机上的全部世界与服务器文件拉回手机；远端数据应在主机上单独备份。Java 运行时是否需要重新安装，以导入后的运行时状态为准。

不要把运行中的世界目录直接当作一致备份，也不要在未确认归档可用前卸载应用。私有实例目录随应用卸载而消失。

## 凭据存储

| 平台 | 保存方式 | 迁移时注意 |
| --- | --- | --- |
| Android | Android Keystore 支持的 AES-GCM 加密 | 直接复制系统设置文件不能替代应用内加密导出 |
| Windows | 当前用户 DPAPI | 不要假定复制配置到另一个 Windows 用户后可以解密 |
| Linux | 系统密钥库 | 密钥库不可用会导致保存失败 |
| HarmonyOS NEXT | Asset Store Kit | 仍需完成真机验证，见[平台状态](https://github.com/WLudy1012/RolithaxLauncher/wiki/HarmonyOS) |

备份口令和归档分开保管。API Key、配对二维码、配对原文与备份文件都不应公开贴进 Issue。

## 管理连接

优先使用 HTTPS，为设备分配完成任务所需的权限。设备丢失或不再使用时，在 Daemon 的 Rolithax 中心撤销配对设备；仅从手机删除连接配置不等于撤销服务端凭据。

关闭配对 API 与撤销设备是不同操作。关闭新配对入口后，已有设备的有效期与撤销状态仍由服务端管理。

## 导出日志用于反馈

Android 在「设置 → 运行日志」查看或导出应用日志。提交前再检查地址、路径、玩家信息和其他个人数据；自动脱敏不能代替自己确认截图与附件内容。

需要定位连接错误时，可提供错误发生阶段、HTTP 状态码、客户端与 Daemon 版本、是否使用代理及脱敏日志。无需提供完整 API Key。

依据：[v1.9.2 安全说明](https://github.com/WLudy1012/RolithaxLauncher/blob/v1.9.2/develop/agent/security.md)、[备份实现](https://github.com/WLudy1012/RolithaxLauncher/blob/v1.9.2/app/src/main/java/com/wludy/rolithax/launcher/data/BackupManager.kt)。
