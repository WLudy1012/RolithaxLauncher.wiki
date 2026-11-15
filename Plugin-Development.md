# 控制台插件开发

控制台插件把日志转换为面板字段，也可以声明经用户确认后发送的命令。当前公开格式为 **SDK 1 声明式包**；Lua 执行与隔离尚未作为可用契约发布。

SDK 与模板均为独立仓库：

- [rolithax-console-sdk](https://github.com/WLudy1012/rolithax-console-sdk)：校验、日志回放与打包工具。
- [rolithax-console-plugin-template](https://github.com/WLudy1012/rolithax-console-plugin-template)：Paper 示例、测试日志与 CI，可用于创建自己的仓库。

使用编码代理协助开发时，可让代理读取 SDK 仓库中的 [Agent Skill](https://github.com/WLudy1012/rolithax-console-sdk/blob/main/skills/rolithax-console-plugin/SKILL.md)，再按同样的校验、回放与打包流程验证结果。

## 开始一个插件

使用 JDK 17 或更新版本构建 SDK：

```sh
git clone https://github.com/WLudy1012/rolithax-console-sdk.git
cd rolithax-console-sdk
./gradlew test installDist
```

Windows 使用 `gradlew.bat`。将 `build/install/rolithax-console-sdk/bin` 加入 PATH，或使用其中脚本的完整路径。

```sh
rolithax-console-sdk init paper-panel example.paper-panel
rolithax-console-sdk validate paper-panel
rolithax-console-sdk replay paper-panel paper-panel/fixtures/logs.txt paper-panel/fixtures/expected.json
rolithax-console-sdk pack paper-panel paper-panel.zip
```

`replay` 可以核对预期字段，失败时返回非零退出码，适合用于 CI。回放始终不发送命令。

## 文件结构

```text
paper-panel/
├── plugin.json
├── ui.xml
├── rules.yaml
└── fixtures/
    ├── logs.txt
    └── expected.json
```

开发目录可以包含测试资料，最终 ZIP 根目录只包含 `plugin.json`、`ui.xml`、`rules.yaml` 三个 UTF-8 文件。不要把整个仓库压缩后直接导入。

### plugin.json：身份与兼容版本

```json
{
  "id": "example.paper-panel",
  "version": "1.0.0",
  "sdkVersion": 1,
  "server": "paper"
}
```

使用自己的命名空间；`rolithax.paper` 为内置插件保留。manifest 最大 8 KiB。完整约束见 [JSON Schema](https://github.com/WLudy1012/rolithax-console-sdk/blob/main/spec/plugin.schema.json)。

### ui.xml：宿主负责渲染

根节点为 `panel`，可用控件包括 `section`、`text`、`status`、`list`、`field` 和 `button`。每个控件必须有唯一 ID 与可读 label。`field` 绑定状态或输入，`action` 关联规则文件中的命令。

布局最多 128 个控件、八层嵌套，文件最大 64 KiB。不要在 XML 中写平台专用窗口代码；Android 与 Windows 宿主负责主题、布局和确认交互。

### rules.yaml：日志规则与命令

格式是两空格缩进的 YAML 映射子集，不是通用 YAML 引擎。使用模板给出的结构：

- `initial`：字段初值。
- `rules`：按声明顺序匹配日志并更新字段。
- `commands`：可申请授权的操作。

匹配可使用 `prefix`、`suffix`、`contains`，同时声明时必须全部满足。`set` 覆盖字段，`append` 保留最近 16 项。规则文件最大 64 KiB；字段、捕获类型和命令参数的完整规则以 [SDK 文档](https://github.com/WLudy1012/rolithax-console-sdk#rulesyaml) 为准。

## 命令与测试

把命令写成明确、有限的动作。需要玩家参数时，使用 SDK 的玩家参数机制；不要把任意日志文本拼接进命令。第三方动作需要用户授权，并在提交前确认。

测试样本至少包含正常事件、类似事件的聊天文本、不匹配行与截断输出。发布时写明实际验证过的服务端版本、日志语言和宿主版本。只在 CLI 回放成功，还不能代表真实服务端日志已经兼容。

完成校验、回放和打包后，在 Launcher 的目标实例控制台导入 ZIP。热加载规则见[结构化控制台](https://github.com/WLudy1012/RolithaxLauncher/wiki/Console-Panels)。
