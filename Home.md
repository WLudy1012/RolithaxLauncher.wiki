# Rolithax Launcher 使用文档

Rolithax Launcher 用于管理 Minecraft Java 服务器。Android 可以在手机上运行服务端，也可以连接已有的 MSLX Daemon；Windows 和 Linux 提供远端管理客户端。

[官网下载](https://rolithax.wludy.xyz/download) · [GitHub Releases](https://github.com/WLudy1012/RolithaxLauncher/releases) · [反馈问题](https://github.com/WLudy1012/RolithaxLauncher/issues)

## 从这里开始

| 你想做什么 | 阅读页面 |
| --- | --- |
| 第一次使用，选好安装包 | [快速开始](https://github.com/WLudy1012/RolithaxLauncher/wiki/Getting-Started) · [下载与安装](https://github.com/WLudy1012/RolithaxLauncher/wiki/Installation) |
| 连接电脑或云主机上的 Daemon | [连接与配对](https://github.com/WLudy1012/RolithaxLauncher/wiki/Connections) |
| 用 Android 手机开服 | [Android 本机开服](https://github.com/WLudy1012/RolithaxLauncher/wiki/Android-Hosting) |
| 管理多个实例、日志与文件 | [实例与文件管理](https://github.com/WLudy1012/RolithaxLauncher/wiki/Server-Management) |
| 安装模组、插件或整合包 | [资源中心](https://github.com/WLudy1012/RolithaxLauncher/wiki/Resource-Center) |
| 用结构化面板查看日志 | [结构化控制台](https://github.com/WLudy1012/RolithaxLauncher/wiki/Console-Panels) |
| 为社区开发控制台插件 | [控制台插件开发](https://github.com/WLudy1012/RolithaxLauncher/wiki/Plugin-Development) |
| 使用 Windows 或 Linux | [桌面端指南](https://github.com/WLudy1012/RolithaxLauncher/wiki/Desktop) |
| 了解原生鸿蒙适配进度 | [HarmonyOS NEXT](https://github.com/WLudy1012/RolithaxLauncher/wiki/HarmonyOS) |
| 迁移设备或保存数据 | [备份与安全](https://github.com/WLudy1012/RolithaxLauncher/wiki/Backup-and-Security) |
| 遇到连接、运行时或安装问题 | [常见问题与排查](https://github.com/WLudy1012/RolithaxLauncher/wiki/Troubleshooting) |
| 从源码构建 | [开发与构建](https://github.com/WLudy1012/RolithaxLauncher/wiki/Building) |

## 文档适用范围

本轮文档以 **Launcher v1.9.3、Daemon 扩展插件 v1.4.0、Rolithax Schema SDK 0.1.0（插件格式 1/2/3）** 为基线，核对日期为 **2026-12-19**。平台能力并不完全相同；HarmonyOS NEXT 的完整 HAP 与真机验证仍未完成。

四面板接入与 Schema 插件中心已在 v1.8.5 发布；桌面端自动更新、CNB 桌面附件镜像与下载源自动测速随 v1.9.2 / 官网更新发布；v1.9.3 将资源中心详情页、自动解析、CurseForge/国内镜像与统一去重带到 Android、Windows 与 Linux。仍待真机或外部环境验收的边界见[版本与功能状态](https://github.com/WLudy1012/RolithaxLauncher/wiki/Release-Status)。安装正式版后找不到入口时，请先核对版本，不必重装或清空数据。

## 三种组件，分别装在哪里

| 组件 | 用途 | 安装位置 |
| --- | --- | --- |
| Rolithax Launcher | 使用界面、管理实例 | 手机或电脑 |
| Rolithax Daemon 扩展插件 | 配对、实例图标、远端资源安装 | MSLX Daemon 主机，文件格式为 DLL |
| 控制台面板插件 | 解析日志并显示交互面板 | Launcher 内的实例控制台，文件格式为 ZIP |

## 相关仓库

- [Launcher 主仓库](https://github.com/WLudy1012/RolithaxLauncher)
- [Daemon 扩展插件](https://github.com/WLudy1012/Rolithax-MSLX-plugin)
- [控制台插件 SDK](https://github.com/WLudy1012/rolithax-console-sdk)
- [Paper 面板模板](https://github.com/WLudy1012/rolithax-console-plugin-template)
- [官网源码](https://github.com/WLudy1012/RolithaxLauncher-website)

Rolithax 是独立第三方项目，与 MSLTeam 没有隶属关系。项目采用 AGPL-3.0，第三方组件许可与完整声明见[主仓库](https://github.com/WLudy1012/RolithaxLauncher)。
