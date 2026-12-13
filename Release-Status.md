# 版本与功能状态

核对日期：**2026-12-12**。本页区分已发布能力、源码能力与待验证项目，避免把工作分支当成正式下载版本。

## 已核对的公开版本

| 项目 | 版本 | 发布内容 |
| --- | --- | --- |
| [Rolithax Launcher](https://github.com/WLudy1012/RolithaxLauncher/releases/tag/v1.8.6) | v1.8.6 | Android APK、Windows x64 安装器、Linux x64 归档、Android JRE 与校验文件 |
| [Daemon 扩展插件](https://github.com/WLudy1012/Rolithax-MSLX-plugin/releases/tag/v1.2.7) | v1.2.7 | DLL 与 ZIP，以及四个平台的 Worker 压缩包；最低 MSLX Daemon 1.7.3 |
| [Rolithax Schema SDK](https://github.com/WLudy1012/rolithax-console-sdk) | 0.1.0（插件格式 1 / 2 / 3） | JSON 元数据、XML 布局、YAML 规则或 Lua 逻辑；校验、日志回放、动作断言与打包 |

SDK 的格式版本与 Launcher 的应用版本不是同一套编号。GitHub 与 CNB 各自构建同一 tag，产物字节与 SHA-256 不同，校验时请使用所选渠道公布的摘要。

## 正式版平台范围

| 能力 | Android | Windows | Linux | HarmonyOS NEXT |
| --- | --- | --- | --- | --- |
| 公开安装包 | APK | EXE / x64 | TAR.GZ / x64 | 尚无已验收 HAP |
| MSLX Daemon 远端管理 | 支持 | 支持 | 支持 | 源码实现，待真机验证 |
| 本机 Java 开服 | 支持（Java 8/17/21/25 按需下载） | 不提供 | 不提供 | 不提供 |
| MSLX / MCSL Future / MCSManager / Pterodactyl 面板 | 支持 | 支持 | 共用共享层，待验收 | 不在当前声明范围 |
| Rolithax Schema 插件中心 | 支持 | 支持 | 不在当前声明范围 | 不在当前声明范围 |
| 粘贴插件配对原文 | 支持 | 支持 | 按地址与 Key 连接 | 按地址与 Key 连接 |

Windows 与 Linux 的实际系统兼容性仍应结合对应环境测试；有安装包不等于所有系统组合都已验证。

## 已随 v1.8.5 / v1.8.6 发布

- 四种面板共用「添加连接」入口；MSLX 支持扫码、粘贴配对原文和 API Key，并显示扩展版本与兼容状态。
- Android 与 Windows 的独立 Schema 插件中心：Git 插件源、带图标目录、完整包与本地 ZIP、版本预检、媒体与原生控件、MCDR 文件动作与宿主机任务。
- Windows 远端管理重做：节点概览、实例工作区、标准云母与系统主题跟随；实例详情把状态和操作集中到页首。
- 资源中心支持 Modrinth 与 CurseForge，筛选可跟随目标实例或手动覆盖。

## 仍需外部验收的边界

- Android 真机上的扫码与粘贴配对、状态栏、公共存储、前台服务、唤醒锁、热点和防火墙权限。
- 平板/横屏导航、短窗口布局与真实触控行为；毛玻璃实时模糊在不同 GPU 上的帧率与发热。
- 不同设备上的进程内 JVM、Java 运行时、Shizuku、多实例和服务端核心兼容性。
- GitHub Actions、CNB 镜像构建与 Beta 预发布、Release 资产下载和更新元数据回退的真实网络结果。
- Windows 和 Linux 桌面与真实 Daemon 的连接、实例控制、文件与属性编辑、资源安装及系统密钥库存取。
- Schema 3 的真实 MCDR 部署、视频播放和 Worker 独立低权限账户部署。
- HarmonyOS NEXT 的 HAP 打包、设备安装和真实 Daemon 交互。

Lua 执行与隔离已随 Schema SDK 0.1.0 提供工具链，但面板格式仍以插件清单声明的 `sdkVersion` 为准，旧版 Launcher 只支持对应旧格式。

## 检查更新

应用下载以[官网](https://rolithax.wludy.xyz/download)、[GitHub Releases](https://github.com/WLudy1012/RolithaxLauncher/releases)和 [CNB Releases](https://cnb.cool/WLudy/RolithaxLauncher/-/releases)的实际附件为准。开发构建可能先于正式版本出现，不要将 CI 工件与稳定版混为一谈。
