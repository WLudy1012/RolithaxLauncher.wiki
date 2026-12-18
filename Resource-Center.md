# 资源中心

正式版 v1.9.2 的资源中心支持 Modrinth 与 CurseForge（CurseForge 搜索需要配置自己的 API Key；v1.9.2 客户端仍为逐版本选择流程），服务端核心下载使用 MSLAPI。新版资源中心（详情页、自动解析与 Windows/Linux 覆盖）尚在本地分支待发布。资源来源、资源类型和安装目标是三个不同的选择：先确认要装到哪个实例，再挑兼容版本。筛选可跟随目标实例，也可以手动覆盖。

## 安装流程

1. 打开资源中心，选择目标实例。
2. 按模组、插件、整合包或数据包分类浏览与搜索。
3. 打开项目详情，选择与目标 Minecraft 版本、核心或加载器相匹配的版本。
4. 检查待安装项、必需依赖和冲突提示。
5. 确认安装；完成后回到目标实例查看文件与日志。

客户端模组不一定能放进服务端。界面显示「兼容性未知」时，也不等于已经确认兼容，应查看项目作者的说明。

## 本机安装与远端安装

| 目标 | 谁下载资源 | 前提 |
| --- | --- | --- |
| Android 本机实例 | 手机 | 目标目录可访问，运行时与核心匹配 |
| 远端 Daemon 实例 | Daemon 主机 | 安装 Rolithax 扩展插件，开启资源安装 API，账户有目标实例权限 |

远端资源文件不会先下载到手机再中转。手机能访问下载源，不代表 Daemon 主机也能访问；远端下载失败时要检查主机网络和磁盘空间。

Rolithax Daemon 扩展插件 **v1.4.0** 支持远端 Modrinth 与 CurseForge 模组安装、国内镜像元数据/下载回退与跨来源依赖等价。公开的 Launcher v1.9.2 客户端只向插件提交 Modrinth 远端项；CurseForge 资源在 v1.9.2 上仍只在本机实例安装，新版客户端将启用远端 CurseForge。

## 安装失败时

- 先检查目标实例、游戏版本与加载器。
- 列表为空时，区分正在加载、网络失败和确实没有匹配版本。
- 下载或解压失败时检查空间，不要绕过摘要校验或手工关闭路径检查。
- 远端功能不可用时，到「Rolithax 中心」确认资源安装开关与账户权限。
- 保留错误提示，必要时查看 Daemon 日志；重复操作前确认上一任务是否仍在执行。

筛选跟随与手动覆盖、CurseForge 搜索和远端安装范围以当前版本为准；能力边界详见[版本与功能状态](https://github.com/WLudy1012/RolithaxLauncher/wiki/Release-Status)。

依据：[资源中心契约](https://github.com/WLudy1012/RolithaxLauncher/blob/v1.9.2/develop/agent/resource-center.md)、[插件远端直装说明](https://github.com/WLudy1012/Rolithax-MSLX-plugin/blob/v1.4.0/Rolithax.Plugin.DaemonExtensions/README.md)。
