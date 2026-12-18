# 连接与配对

本页说明 MSLX Daemon 的连接方式。MCSL Future、MCSManager 10 和 Pterodactyl 与 MSLX Daemon 共用「添加连接」入口，能力范围见[版本与功能状态](https://github.com/WLudy1012/RolithaxLauncher/wiki/Release-Status)。

## 手动连接

在客户端添加连接，填写名称、Daemon 地址和 API Key。名称只用于区分连接，地址需要指向实际提供 Daemon API 的服务。

```text
https://daemon.example.com:8443
```

保留正确的协议、端口以及部署所需路径。未写协议时默认使用 HTTPS。Android 可保存备用地址，但这些地址应当指向同一台 Daemon，不要把另一个面板的地址当成备用地址。

API Key 决定可见实例与可执行操作。连接成功但列表为空时，先检查当前账户的实例权限，而不是立即更换为管理员密钥。

## 安装 Daemon 扩展插件

配套插件的正式版为 [v1.3.2](https://github.com/WLudy1012/Rolithax-MSLX-plugin/releases/tag/v1.3.2)，最低要求 **MSLX Daemon 1.7.3**，其 `MinSDKVersion` 同为 `1.7.3`。CNB 渠道同样提供 v1.3.2 的 DLL、ZIP 与各平台 Worker 包。

1. 下载 `Rolithax.Plugin.DaemonExtensions.dll`，或解压发布 ZIP。
2. 将 DLL 放入 **Daemon 实际数据目录**下的 `Plugins/`。
3. 重启 Daemon，或在宿主插件管理中热加载。
4. 刷新 WebPanel，打开独立菜单「Rolithax 中心」。

宿主机任务需要 Worker。管理员可在「Rolithax 中心」下方「宿主机 Worker」卡片一键部署（插件内嵌四平台归档）：它会解压 Worker、生成本机通道配置并以 Daemon 当前账户启动（兼容模式）。任务清单仍需主机管理员在 `worker-config.json` 中登记并重启 Worker；生产环境更建议按 Worker 文档用独立低权限账户部署。配对设备规律使用插件 API 时会自动续签租约，长期闲置设备仍会到期。

升级时先停止 Daemon，避免同时保留新旧程序集。保留 `PluginsData/mslx-pair/`、`PluginsData/mslx-icon/` 与 Daemon 用户数据。

## Android 扫码配对

1. 在「Rolithax 中心」确认对外地址是手机能够访问的地址。
2. 选择需要授予的实例权限与有效期，生成配对二维码。
3. 在 Android 添加 Daemon 页面使用「扫码配对」。
4. 核对地址；若是 HTTP，阅读明文连接提示后再决定是否继续。
5. 配对完成后，在实例列表确认目标服务器可见。

配对码是一次性的，当前有效期为 120 秒。过期或已使用时重新生成，不要反复扫描同一个码。配对后签发的设备凭据有独立有效期，管理员可以在设备列表撤销。

Android 与 Windows 都支持粘贴配对原文（v1.8.5 起）。原文是以 `mslxp1:` 开头的完整内容，不要截取一部分，也不要公开发送给别人。

## 管理扩展 API

「Rolithax 中心」可查看配对、实例图标和资源安装的启用状态。已认证用户可读取状态，修改开关需要管理员权限。

- 关闭配对会影响新配对操作，不等于撤销已有设备；撤销设备请使用设备管理。
- 关闭资源安装后，不再接受新安装任务；已有任务仍可查询和取消。
- 远端资源直装需要资源安装 API 已开启，并且当前账户拥有目标实例权限。

## HTTPS 与证书

默认使用 HTTPS。确需 HTTP 时，只在可信网络下显式启用；HTTP 会明文传输凭据。不同平台处理自签证书的方式不同，Linux 需要通过可信渠道核对证书指纹，HarmonyOS NEXT 当前使用系统信任的证书。

出现反向代理错误、HTML 登录页或证书错误时，按[连接排查顺序](https://github.com/WLudy1012/RolithaxLauncher/wiki/Troubleshooting#daemon-连接失败)处理，不要把所有错误都当作 API Key 错误。

依据：[插件安装与权限契约](https://github.com/WLudy1012/Rolithax-MSLX-plugin/blob/v1.3.2/Rolithax.Plugin.DaemonExtensions/README.md)、[Android v1.9.2 连接页](https://github.com/WLudy1012/RolithaxLauncher/blob/v1.9.2/app/src/main/java/com/wludy/rolithax/launcher/ui/connect/ConnectScreen.kt)。
