# 开发与构建

本页提供构建入口。若要复现本文档对应的正式版，在独立克隆中检出 `v1.9.2`；若参与开发，遵循主仓库当前的协作与分支规则。

```sh
git clone https://github.com/WLudy1012/RolithaxLauncher.git
cd RolithaxLauncher
git checkout v1.9.2
```

## 模块

| 目录 | 职责 |
| --- | --- |
| `app` | Android UI、本机引擎、Android 集成 |
| `shared` | Kotlin Multiplatform 模型、协议与共享业务 |
| `windows` | .NET 10 / WinUI 3 宿主，经 C ABI 调用 Kotlin/Native |
| `desktop` | Linux Compose Desktop 宿主 |
| `harmony` | ArkTS 与独立鸿蒙原生桥接工程 |

控制台 SDK、面板模板、Daemon 扩展和官网各有独立仓库，见[项目首页](https://github.com/WLudy1012/RolithaxLauncher/wiki/Home)。

## Android

需要 JDK 17 或更新版本、Android SDK Platform 35、NDK `28.2.13676358`。编译目标与最低运行版本不同：本版本 `minSdk = 24`。

```sh
./gradlew :app:compileDebugKotlin
./gradlew :app:testDebugUnitTest
./gradlew :app:assembleDebug
```

Windows 使用 `gradlew.bat`。首次同步需要联网。Release 构建还需要自己的签名配置；不要把签名文件、口令或其 Base64 内容提交到仓库。

## Windows

需要 .NET 10 SDK 与 Kotlin/Native 工具链。先构建 `shared` 的 Windows DLL，再将其路径交给 WinUI 工程。

```powershell
.\gradlew.bat '-Prolithax.windowsNative=true' '-Pkotlin.native.distribution.downloadFromMaven=true' :shared:linkReleaseSharedMingwX64
$core = (Get-ChildItem .\shared\build\bin\mingwX64\releaseShared\*rolithax_core.dll | Select-Object -First 1).FullName
dotnet publish .\windows\Rolithax.Windows.csproj -c Release -r win-x64 --self-contained -p:RolithaxCorePath="$core" -o .\windows\build\publish
```

保留 publish 目录中的完整依赖。安装器的打包方式见 [Windows README](https://github.com/WLudy1012/RolithaxLauncher/blob/v1.9.2/windows/README.md)。

## Linux

桌面打包使用 JDK 21。完整工程仍包含 Android 模块，应准备相应 SDK。

```sh
./gradlew :shared:desktopTest :desktop:test
./gradlew :desktop:run
./gradlew :desktop:createDistributable
```

无显示会话的 CI 可使用 Xvfb。产物目录为 `desktop/build/compose/binaries/main/app/RolithaxLauncher`，应按完整应用目录分发。

## HarmonyOS NEXT

使用 DevEco Studio、完整华为 SDK 与 Kuikly Kotlin/Native 工具链。原生库构建任务是：

```sh
./gradlew -p harmony/kmp-domain prepareHarmonyNative
```

完整 HAP、签名与真机验证步骤见[鸿蒙工程说明](https://github.com/WLudy1012/RolithaxLauncher/blob/v1.9.2/harmony/README.md)。此任务成功只代表原生部分的构建结果。

## 贡献与发布

主仓库日常开发使用 `dev`，`main` 通过 Pull Request 和必需检查合入。推送 `release*` 分支会触发发布，不应将其作为普通测试分支。具体版本、CI、签名与镜像流程以[交付文档](https://github.com/WLudy1012/RolithaxLauncher/blob/main/develop/agent/delivery.md)为准。

Wiki 是独立 Git 仓库，文档修改不会触发应用发版。修改某个平台能力后，也请更新[版本与功能状态](https://github.com/WLudy1012/RolithaxLauncher/wiki/Release-Status)，注明实际验证范围。
