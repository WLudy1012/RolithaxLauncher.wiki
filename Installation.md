# 下载与安装

优先使用[官网下载页](https://rolithax.wludy.xyz/download)或 [GitHub Releases](https://github.com/WLudy1012/RolithaxLauncher/releases)。Android 也提供 [CNB 镜像](https://cnb.cool/WLudy/RolithaxLauncher/-/releases)，下载时留意所选来源的版本号。

## 选择安装包

| 平台 | 文件 | 要求与用途 |
| --- | --- | --- |
| Android | `RolithaxLauncher.apk` | Android 7.0 / API 24 起；APK 包含 ARM64 与 x86_64 原生库；本机开服与远端管理 |
| Windows | `RolithaxLauncher-Windows-x64-Setup.exe` | Windows 10 1809 起，x64；远端管理 |
| Linux | `RolithaxLauncher-Linux.tar.gz` | x64 图形桌面；远端管理 |
| HarmonyOS NEXT | 当前正式 Release 无 HAP | 查看[适配状态](https://github.com/WLudy1012/RolithaxLauncher/wiki/HarmonyOS)，不要把 Android APK 当作原生鸿蒙安装包 |

Android 最低版本不等于所有设备都适合开服。服务端核心、模组、可用内存和 CPU 架构都会影响实际运行。

## Android

下载 APK 后使用系统安装器安装，按需允许浏览器或文件管理器安装应用。当前只发布一个 APK，不捆绑 JRE；首次本机开服时再下载对应运行时。远端管理不需要在手机上安装 JRE。

当前包名为 `com.wludy.rolithax.launcher`。同包名且签名一致才能覆盖升级；遇到旧包名或签名不一致时，先完成[加密导出与备份](https://github.com/WLudy1012/RolithaxLauncher/wiki/Backup-and-Security)，再处理迁移。不要直接卸载保存了私有实例数据的旧应用。

## Windows

运行 EXE，按安装向导选择目录和快捷方式。安装包包含 .NET、Windows App SDK 与原生桥接库，不需要另外安装开发 SDK。安装器默认使用当前用户目录；升级和卸载保留连接与外观配置。

## Linux

在下载目录解压并启动：

```sh
tar -xzf RolithaxLauncher-Linux.tar.gz
./RolithaxLauncher/bin/RolithaxLauncher
```

归档已经包含 Java 运行时。保留解压后的完整目录，不要只复制启动脚本。使用图形桌面运行，凭据保存还需要可用的系统密钥库。

## 校验下载文件

从同一个发布来源取得安装包及其公布的摘要。不要混用不同构建来源的 SHA-256。

Windows PowerShell：

```powershell
Get-FileHash .\RolithaxLauncher.apk -Algorithm SHA256
```

Linux：

```sh
sha256sum RolithaxLauncher-Linux.tar.gz
```

将输出与发布页或 `SHA256SUMS.txt` 对应条目逐字比较。不一致时重新下载，不要忽略校验错误继续安装。

## 稳定版与测试版

无后缀的 `v*` Tag 为稳定版，`-Beta` 为测试版，`-Force` 为强制更新标记。Android 的更新渠道在设置页选择，测试渠道也接收稳定版。CI 工件属于开发构建，不等于正式 Release。

依据：[v1.9.2 发布说明](https://github.com/WLudy1012/RolithaxLauncher/releases/tag/v1.9.2)、[Android 构建配置](https://github.com/WLudy1012/RolithaxLauncher/blob/v1.9.2/app/build.gradle.kts)、[Windows 说明](https://github.com/WLudy1012/RolithaxLauncher/blob/v1.9.2/windows/README.md)。
