# 控制台插件开发

控制台插件把日志转换为面板字段，也可以在用户确认后发送声明好的命令。当前插件格式为 **`sdkVersion` 1、2、3**：格式 2 增加多参数命令、`number`/`percent` 捕获与 Lua；格式 3 增加媒体、标签页/折叠组/开关/选项控件、版本预检、文件动作与宿主机任务及 Lua 结果回调。

**规范与工具以 SDK 仓库为准：**

- [Rolithax Schema SDK](https://github.com/WLudy1012/rolithax-console-sdk)：工具版本 0.1.0，提供创建、校验、回放、动作断言、基准测试、打包、插件源索引与 fetch，内置与 Launcher 相同的 C++ 解析引擎。**插件格式**见 [format.md](https://github.com/WLudy1012/rolithax-console-sdk/blob/main/spec/format.md)，**插件源协议**见 [repository.md](https://github.com/WLudy1012/rolithax-console-sdk/blob/main/spec/repository.md)。
- [rolithax-console-plugin-template](https://github.com/WLudy1012/rolithax-console-plugin-template)：SDK 2/3 的 YAML 与 Lua 模板及动作回归样本。
- Agent Skill：[rolithax-schema-plugin](https://github.com/WLudy1012/rolithax-console-sdk/blob/main/skills/rolithax-schema-plugin/SKILL.md)。

`doctor` 显示的 SDK/运行时版本（当前 0.1.0）与清单里的 `sdkVersion` 是不同维度；`init` 默认生成 SDK 3 项目，面向旧版 Launcher 时加 `--sdk-version 2`，SDK 1 仅保留读取兼容。

## 开始一个插件

优先使用 SDK CI 产出的 Windows / Linux / macOS 工具包；从源码构建需要 Rust、CMake 3.22+ 与支持 C++17 的编译器：

```sh
cargo build --locked --release
cmake -S ../RolithaxLauncher/native/schema -B build/schema -DCMAKE_BUILD_TYPE=Release
cmake --build build/schema --config Release --parallel
export ROLITHAX_SCHEMA_CLI="$PWD/build/schema/rolithax-schema"
export PATH="$PWD/target/release:$PATH"

rolithax-schema-sdk doctor
rolithax-schema-sdk init paper-panel example.paper-panel
rolithax-schema-sdk check paper-panel
rolithax-schema-sdk test paper-panel
rolithax-schema-sdk pack paper-panel paper-panel.zip
```

Lua 模板加 `--engine lua`。完整的命令、版本矩阵、控件/规则/参数/资产限制与示例见 SDK README 与格式规范。

## 包与兼容

ZIP 根目录只包含插件清单、界面与规则（或 `business.lua`）及清单声明的 `assets/` 媒体；不要把整个仓库压缩后导入。SDK 3 的媒体可以内嵌在包内或声明为 HTTPS 外链并带大小与 SHA-256，由客户端安装时校验。SDK 1/2 包与未压缩总量限 512 KiB；SDK 3 三项预算分别是：定义 + 全部声明资产（含外链 `size`）≤128 MiB、生成/下载 ZIP ≤128 MiB、安装时 ZIP + 外链资产 ≤128 MiB。

`plugin.json` 的 `sdkVersion` 声明插件格式；客户端启用前检查声明版本，已知不兼容会阻止启用。`preflight` 是另一项功能：它在启用时核对模组/服务端插件/MCDR 组件的精确版本，规则见[结构化控制台](https://github.com/WLudy1012/RolithaxLauncher/wiki/Console-Panels)与 [Rolithax Schema 开发说明](https://github.com/WLudy1012/RolithaxLauncher/blob/main/develop/agent/rolithax-schema.md)。

## 规则、命令与动作

YAML 规则按声明顺序匹配日志并更新字段；格式 3 支持 `exclude` 跳过匹配行、`capture: "boolean"` 提取开关状态。Lua 可接收预检和动作结果。控件、属性、捕获与参数校验器的版本门槛见格式规范的能力矩阵。

把命令写成明确、有限的动作，用户输入必须声明为 `inputs` 参数并经过类型校验，不要把任意日志文本拼接进命令。SDK 3 的 `actions` 是文件动作和宿主机任务；控制台命令同样需要按实例授权，每次执行前确认准确内容。导入插件或回放日志本身不会发送命令。

## 测试与发布

至少准备正常事件、类似事件的聊天文本、不匹配行与截断输出样本；用 `test-actions`（或随 `test` 一起）断言授权、参数约束与确切命令/意图。`test` 会运行 `fixtures` 根及一级子目录中的日志用例和 `fixtures/actions.json`。发布时写明验证过的服务端版本、日志语言和宿主版本；CLI 回放成功不代表真实服务端日志已经兼容。

插件源维护时运行 `rolithax-schema-sdk source-index ROOT` 与 `--check`：它会校验并更新 README 中所有 V1/V2 围栏（V2 同时更新图标），客户端 `fetch` 在 V2 存在时优先读取 V2。完成后在实例控制台或 Schema 插件中心导入 ZIP 或添加仓库源；授权与热加载规则见[结构化控制台](https://github.com/WLudy1012/RolithaxLauncher/wiki/Console-Panels)。
