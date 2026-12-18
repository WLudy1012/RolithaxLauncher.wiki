# 资源中心

v1.9.3 的资源中心在 Android、Windows 与 Linux 上统一为「点击资源进入详情页 → 加入安装清单 → 统一自动解析 → 确认安装」流程：**不再手动选择资源版本**。默认来源为「全部来源」，并行检索 Modrinth 与 CurseForge，按 slug/规范化名称去重后交替合并；也可只选 Modrinth 或 CurseForge。

## 数据来源与镜像

- **Modrinth**：模组、插件、整合包、数据包。官方 v3 API 优先，失败回退 MCIM v2 镜像。
- **CurseForge**：模组（仅 mod）。通过 MSLAPI 公共令牌经 MCIM 镜像接入，**无需个人 API Key**，镜像失败回退官方 API；可选配置的个人 Key 只发送官方 API。Android 本机与远端、Windows 与 Linux 远端均支持；远端安装需要 Rolithax Daemon 插件 **v1.4.0+**。
- **下载镜像**：资源文件按 MCIM → MSLMC → 原始 CDN 逐个尝试，并校验主机、摘要与长度；整合包清单的全部下载地址同样回退。远端 Daemon 插件负责自己的下载与校验。
- **中文简介**：通过 MCIM 翻译接口批量翻译，失败保留原文。

## 安装流程

1. 打开资源中心，确认目标实例、Minecraft 版本与加载器（Windows/Linux 在资源页顶部填写或从实例核心识别；Android 详情页可更换目标实例）。
2. 按模组、插件、整合包或数据包分类浏览与搜索；可筛选来源并切换「适配服务端」。
3. 点击资源进入详情页查看完整介绍；主操作「加入安装清单 / 从安装清单移除」位于首屏顶部，无需滚动整篇介绍。
4. 在安装清单点「自动解析」（Android 打开清单时自动解析）：解析器按目标选择兼容版本、递归补齐必需依赖、检测版本约束/不兼容/文件名冲突，并在最新版冲突时回溯旧版。跨来源等价的依赖只保留一个条目。
5. 确认解析结果无阻断后安装；远端任务会显示进度，可刷新或取消。安装完成后清单清空。

自动解析排序为稳定版优先、同类型发布时间新优先，再按自然版本号兜底；选择 beta/alpha 会显示警告。无法解决时返回空安装集合与明确阻断原因，不会部分安装。

## 本机安装与远端安装

| 目标 | 谁下载资源 | 前提 |
| --- | --- | --- |
| Android 本机实例 | 手机 | 目标目录可访问，运行时与核心匹配 |
| Android 远端实例 | Daemon 主机 | 安装 Rolithax 插件 v1.4.0+，开启资源安装 API，账户有目标实例权限 |
| Windows / Linux 远端实例 | Daemon 主机 | 同上；资源中心同样支持来源选择、详情页、清单与自动解析 |

远端资源文件不会先下载到客户端再中转。客户端能访问下载源，不代表 Daemon 主机也能访问；远端下载失败时要检查主机网络和磁盘空间。

数据包会安装到实例实际 `server.properties` 的 `level-name` 对应世界下的 `datapacks/`（缺失才回退 `instance.json` 与 `world`）。

## 安装失败时

- 先检查目标实例、游戏版本与加载器；空版本或模组/插件/整合包缺少 loader 会被阻断（纯数据包可无 loader，但其模组依赖仍需要 loader）。
- 列表为空时，区分正在加载、网络失败和确实没有匹配版本；「一个来源失败且另一个来源无结果」会提示部分资源来源不可用，可重试。
- CurseForge 详情：介绍确认不存在（两条路由均 404）才显示暂无介绍；5xx/网络失败会显示错误与重试。
- 下载或解压失败时检查空间，不要绕过摘要校验或手工关闭路径检查。
- 远端功能不可用时，到「Rolithax 中心」确认资源安装开关、插件版本与账户权限，并保留错误提示或查看 Daemon 日志。
- 解析/安装进行中不要离开资源页（Linux 会阻止离开并保留任务与取消入口）；Windows 任务失败/取消后会恢复清单操作，完成后清空清单。

能力边界详见[版本与功能状态](https://github.com/WLudy1012/RolithaxLauncher/wiki/Release-Status)。

依据：[资源中心契约](https://github.com/WLudy1012/RolithaxLauncher/blob/v1.9.3/develop/agent/resource-center.md)、[插件远端直装说明](https://github.com/WLudy1012/Rolithax-MSLX-plugin/blob/v1.4.0/Rolithax.Plugin.DaemonExtensions/README.md)。
