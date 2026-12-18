# 版本与功能状态

核对日期：**2026-12-19**。本页区分已发布能力、源码能力与待验证项目，避免把工作分支当成正式下载版本。

## 已核对的公开版本

| 项目 | 版本 | 发布内容 |
| --- | --- | --- |
| [Rolithax Launcher](https://github.com/WLudy1012/RolithaxLauncher/releases/tag/v1.9.3) | v1.9.3 | Android APK、Windows x64 安装器、Linux x64 归档、Android JRE 与校验文件；资源中心详情页/自动决策/CurseForge/国内镜像跨平台 |
| [Daemon 扩展插件](https://github.com/WLudy1012/Rolithax-MSLX-plugin/releases/tag/v1.4.0) | v1.4.0 | DLL 与 ZIP（内嵌四平台 Worker），以及四个平台的独立 Worker 压缩包；新增 CurseForge 远端安装、Modrinth/CurseForge 国内镜像与跨来源依赖等价；最低 MSLX Daemon 1.7.3 |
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
| 新版资源中心（详情页/自动解析/CurseForge/镜像） | 支持（本机与远端） | 支持（远端，需插件 v1.4.0+） | 支持（远端，需插件 v1.4.0+） | 不在当前声明范围 |

Windows 与 Linux 的实际系统兼容性仍应结合对应环境测试；有安装包不等于所有系统组合都已验证。

## 已随 v1.9.3 发布

- **资源中心跨平台重构**：Android、Windows 与 Linux 统一为详情页 + 安装清单 + 自动解析；不再手动选版本。自动选择兼容版本、递归补齐必需依赖、检测不兼容与文件名冲突并回溯旧版；跨来源等价依赖合并去重。
- **CurseForge 与国内镜像**：全部来源并行聚合 Modrinth 与 CurseForge；CurseForge 通过 MSLAPI 公共令牌经 MCIM 镜像接入（无需个人 Key，失败回退官方）；Modrinth API 官方优先、失败回退 MCIM v2；下载优先 MCIM/MSLMC 再回退原始 CDN。
- **远端 CurseForge**：Android 远端、Windows 与 Linux 经 Rolithax 插件 v1.4.0+ 安装 CurseForge 模组与 Modrinth 资源；插件校验元数据、依赖、摘要与主机白名单。
- **Android 修复**：详情页主操作固定在首屏顶部；数据包按实际 `server.properties` 的 `level-name` 安装；更新下载取消竞态、核心下载主机白名单、重置 API Key 提示；单来源失败不再误报无资源，CurseForge 介绍加载失败可重试。
- **Windows/Linux 资源中心**：支持 Modrinth/CurseForge 来源、详情页、清单、自动解析结果、确认安装与任务进度/取消；解析/安装期间锁定清单。
- 对应版本包含 Android APK、Android JRE 归档、Windows x64 安装程序、Linux x64 归档与统一 `SHA256SUMS.txt`。

## v1.9.2（历史）

- **桌面端自动更新**：Windows 客户端启动时与「设置 → 应用更新」检查正式版，下载并校验 SHA-256 后静默安装；Linux 客户端自动检查并下载校验归档到下载目录，提示解压替换。GitHub 不可达时回退 CNB。
- **CNB 桌面附件镜像**：CNB Release 现在同时提供 Windows 安装程序与 Linux 归档，并与 GitHub 的 `SHA256SUMS.txt` 校验一致。
- **官网**：下载页按实测延迟自动选择 GitHub/CNB 下载源，稳定版与 Beta 渠道分开；稳定版快照更新到 v1.9.2，Beta 直达 `/download?channel=beta`。
- 四种面板共用「添加连接」入口；MSLX 支持扫码、粘贴配对原文和 API Key，并显示扩展版本与兼容状态。
- Android 与 Windows 的独立 Schema 插件中心：Git 插件源、带图标目录、完整包与本地 ZIP、版本预检、媒体与原生控件、MCDR 文件动作与宿主机任务。
- Windows 远端管理重做：节点概览、实例工作区、标准云母与系统主题跟随；实例详情把状态和操作集中到页首。
- 资源中心支持 Modrinth 与 CurseForge，筛选可跟随目标实例或手动覆盖（逐版本选择旧流程）。

## 插件 v1.4.0

- 资源中心远端直装支持 CurseForge 模组（`provider=curseforge`，仅 `mod`）：通过 MSLAPI 公共令牌经 MCIM 镜像读取元数据（失败回退官方），校验游戏版本、加载器、服务端环境、SHA-1 与依赖，并按 MCIM → MSLMC → 官方 CDN 下载候选逐项校验。
- Modrinth 安装元数据优先官方 v3 API，官方不可达时回退 MCIM Modrinth v2 镜像；文件与整合包 manifest 的全部下载地址优先国内镜像并回退原始 CDN。
- 跨来源依赖按 `slug`/规范化名称等价复用：无固定版本的必需依赖可由另一来源已选项满足，固定版本与不兼容冲突仍严格阻断；空目标版本/缺少必要加载器在访问网络前拒绝。
- 数据包世界名解析与客户端对齐：读取 `server.properties` 的 `level-name`（支持空白/`=`/`:`/注释），缺失回退 `instance.json` 与 `world`。
- 插件 v1.4.0 已随 Launcher v1.9.3 启用远端 CurseForge；仍兼容使用旧流程的 v1.9.2 客户端（旧客户端仅提交 Modrinth 远端项）。

## 插件 v1.3.3

- 插件 DLL 内嵌 Windows/Linux/macOS 四平台 Worker，管理员可在「Rolithax 中心 → 宿主机 Worker」一键部署、更新、启动与停止；更新/重新部署保留任务清单，插件升级自动更新旧 Worker。
- 修复 Linux/macOS 停止或重新部署后 socket 残留导致无法再启动；Unix socket 放入用户主目录私有目录并校验权限，规避 AF_UNIX 路径上限。
- 一键部署采用同账户兼容模式，隔离性低于独立低权限账户部署；生产环境仍建议按 Worker 文档手动安装。
- 修复 1.3.0 一键部署启动失败：支持 Daemon 以管理员/SYSTEM/root 运行的同账户模式；插件数据目录位于 OneDrive 等重解析点时自动回退到本地应用数据目录；启动失败会显示具体原因与日志路径。
- 修复 Modrinth v3 兼容性校验：读取顶层 `environment`、`project_types`、`mrpack_loaders`，区分数据包加载器；数据包装到 MCDR/自定义 `server.properties` 对应世界目录。
- 配对设备租约到期或签发链失效时立即失败关闭（即使删除用户失败）；撤销/过期/替换设备会取消该用户运行中的资源安装任务，管理员可查看/取消任意任务。
- 自动续签在中断超过 2 天后重新计算活跃日；初始 TTL 是首次租期，规律使用可滚动续签，单次最多延长到当前 + 365 天。
- 实例图标的公网判断严格排除私网/回环/链路本地/组播 IPv4、IPv6 与内部域名。
- 修复 CNB 渠道 1.3.1 的插件程序集版本被测试重建覆盖为 `1.0.0` 的问题，1.3.2 起两个渠道版本一致。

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
