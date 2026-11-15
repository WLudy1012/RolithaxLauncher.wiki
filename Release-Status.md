# 版本与功能状态

核对日期：**2026-11-15**。本页区分已发布能力、源码能力与待验证项目，避免把工作分支当成正式下载版本。

## 已核对的公开版本

| 项目 | 版本 | 发布内容 |
| --- | --- | --- |
| [Rolithax Launcher](https://github.com/WLudy1012/RolithaxLauncher/releases/tag/v1.8.3) | v1.8.3 | Android APK、Windows x64 安装器、Linux x64 归档、Android JRE 与校验文件 |
| [Daemon 扩展插件](https://github.com/WLudy1012/Rolithax-MSLX-plugin/releases/tag/v1.2.6) | v1.2.6 | DLL 与 ZIP；最低 MSLX Daemon 1.7.3 |
| [控制台插件 SDK](https://github.com/WLudy1012/rolithax-console-sdk) | 格式 SDK 1 | JSON 元数据、XML UI、YAML 规则；校验、回放与打包 |

SDK 的格式版本与 Launcher 的应用版本不是同一套编号。

## 正式版平台范围

| 能力 | Android | Windows | Linux | HarmonyOS NEXT |
| --- | --- | --- | --- | --- |
| 公开安装包 | APK | EXE / x64 | TAR.GZ / x64 | 尚无已验收 HAP |
| MSLX Daemon 远端管理 | 支持 | 支持 | 支持 | 源码实现，待真机验证 |
| 本机 Java 开服 | 支持 | 不提供 | 不提供 | 不提供 |
| 控制台 SDK 1 面板 | 支持 | 支持 | 不在当前声明范围 | 不在当前声明范围 |
| 粘贴插件配对原文 | v1.8.3 尚无入口 | 支持 | 按地址与 Key 连接 | 按地址与 Key 连接 |

Windows 与 Linux 的实际系统兼容性仍应结合对应环境测试；有安装包不等于所有系统组合都已验证。

## 正在开发，尚不属于 v1.8.3

以下工作不能视为已有正式版功能：

- Android 连接页重做，以及粘贴插件配对原文连接。
- 部分反向代理场景下的 Daemon 连接修复。
- MCSL Future、MCSManager 10.x 和 Pterodactyl 的多面板接入。
- 资源中心筛选修正、手动筛选增强与 CurseForge Provider。

这些功能正式发布后，应按 Release 说明更新本页，并补充实际可用的平台和操作范围。不要仅因共享层出现了实现，就宣称所有客户端已经接入。

Lua 执行与隔离尚未成为公开可用的控制台 SDK 契约。当前面板开发请使用 [SDK 1 声明式格式](https://github.com/WLudy1012/RolithaxLauncher/wiki/Plugin-Development)。

## 检查更新

应用下载以[官网](https://rolithax.wludy.xyz/download)、[GitHub Releases](https://github.com/WLudy1012/RolithaxLauncher/releases)和 [CNB Releases](https://cnb.cool/WLudy/RolithaxLauncher/-/releases)的实际附件为准。开发构建可能先于正式版本出现，不要将 CI 工件与稳定版混为一谈。
