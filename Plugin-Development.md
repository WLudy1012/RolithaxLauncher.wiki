# 控制台插件开发

控制台插件把日志转换为面板字段，也可以在用户确认后发送声明好的命令。当前公开的插件格式为 **`sdkVersion` 1、2、3**。格式 3 增加图片与视频、原生组合控件、版本预检、MCDR 文件动作和需要单独授权的宿主机任务，并可用 YAML 规则或 Lua 逻辑。

SDK 与模板均为独立仓库：

- [rolithax-console-sdk](https://github.com/WLudy1012/rolithax-console-sdk)：Rolithax Schema SDK（工具版本 0.1.0），提供创建、校验、日志回放、动作断言、基准测试与打包命令，内置与 Launcher 相同的 C++ 解析引擎。
- [rolithax-console-plugin-template](https://github.com/WLudy1012/rolithax-console-plugin-template)：多引擎模板与授权回归样本，可用于创建自己的仓库。

使用编码代理协助开发时，可让代理读取 SDK 仓库中的 [Agent Skill](https://github.com/WLudy1012/rolithax-console-sdk/blob/main/skills/rolithax-console-plugin/SKILL.md)，再按同样的校验、回放与打包流程验证结果。

## 开始一个插件

优先使用 SDK CI 产出的 Windows / Linux / macOS 工具包；从源码构建需要 Rust、CMake 3.22+ 与支持 C++17 的编译器：

```sh
cargo build --locked --release
cmake -S ../RolithaxLauncher/native/schema -B build/schema -DCMAKE_BUILD_TYPE=Release
cmake --build build/schema --config Release --parallel
export ROLITHAX_SCHEMA_CLI="$PWD/build/schema/rolithax-schema"

rolithax-schema-sdk init paper-panel example.paper-panel
rolithax-schema-sdk check paper-panel
rolithax-schema-sdk replay paper-panel paper-panel/fixtures/logs.txt paper-panel/fixtures/expected.json
rolithax-schema-sdk pack paper-panel paper-panel.zip
```

Lua 模板使用 `--engine lua`，面向旧版 Launcher 时加 `--sdk-version 2`。`doctor` 会列出引擎支持的格式版本、批量回放上限与 YAML 能力。完整的命令列表与平台说明见 [SDK README](https://github.com/WLudy1012/rolithax-console-sdk#readme)。

## 包结构与兼容版本

`plugin.json` 的 `sdkVersion` 声明插件格式（1、2 或 3）。Launcher 在启用前检查声明版本：已知不兼容会阻止启用，查不到版本时由用户确认或运行管理员登记的只读检查。

ZIP 根目录只包含插件清单、界面与规则（或 Lua）及声明需要的资源；媒体与原生布局约束以 SDK 的 `spec/format.md` 与官方模板为准。不要把整个仓库压缩后直接导入。

## 规则与命令

YAML 规则按声明顺序匹配日志并更新字段；格式 3 支持用 `exclude` 跳过匹配行、用 `capture: "boolean"` 提取开关状态。Lua 逻辑可以接收预检和操作结果。

把命令写成明确、有限的动作。需要玩家参数时使用 SDK 的玩家参数机制，不要把任意日志文本拼接进命令。第三方动作与宿主机任务需要用户授权，并在每次提交前确认准确内容；导入插件或回放日志本身不会发送命令。

## 测试与发布

测试样本至少包含正常事件、类似事件的聊天文本、不匹配行与截断输出。`test` 会依次运行 fixtures 本身与一级子目录中的用例，`test-actions` 断言授权、参数约束与确切的命令内容。发布时写明实际验证过的服务端版本、日志语言和宿主版本；只在 CLI 回放成功，还不能代表真实服务端日志已经兼容。

完成校验、回放和打包后，在实例控制台或 Schema 插件中心导入 ZIP。授权与热加载规则见[结构化控制台](https://github.com/WLudy1012/RolithaxLauncher/wiki/Console-Panels)。
