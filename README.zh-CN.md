> English: [README.md](README.md)

# Migo Examples

[Migo](https://github.com/minigame-labs/migo-runtime)(原生 HTML5 / 小游戏运行时)的宿主集成示例仓库。

已支持的平台:

| 目录 | 宿主 |
|---|---|
| [`android-java/`](android-java/) | Android, Java/Kotlin SDK |
| [`linux-cmake/`](linux-cmake/) | Linux,经 CMake 使用 C ABI |
| [`windows-cmake/`](windows-cmake/) | Windows,经 CMake 使用 C ABI |
| [`openharmony/`](openharmony/) | OpenHarmony,经 ArkUI XComponent 使用 C ABI |
| [`apple-swift/`](apple-swift/) | iOS 与 macOS,经 `MigoGameView` 使用 Swift |

游戏内容位于 [`games/`](games/),每个游戏一个目录。一个游戏目录包含
`game.js`(入口文件)和 `game.json`。所有宿主示例都运行 `demo`;Android、Linux 与
Windows 示例还可以按名称运行其他游戏。`wx-adapter-demo` 只能在 Android 上运行(见其
[README](games/wx-adapter-demo/README.md))。

## 运行时版本

Migo 各平台分开发布,因此每个平台钉在各自的 release 上:

| 平台取值 | 版本文件 |
|---|---|
| `android-aar` | [`migo-version.txt`](migo-version.txt) |
| `linux-sdk` | [`migo-linux-version.txt`](migo-linux-version.txt) |
| `windows-sdk` | [`migo-windows-version.txt`](migo-windows-version.txt) |
| `ohos-sdk` | [`migo-ohos-version.txt`](migo-ohos-version.txt) |
| `apple-sdk` | [`migo-apple-version.txt`](migo-apple-version.txt) |

## 下载

每个发布 tag `vX.Y.Z`（即钉版本文件所指的运行时版本）都会在
[Releases](https://github.com/minigame-labs/migo-examples/releases) 和
[下载页](https://minigame-labs.com/download.html)（有国内镜像）发布每个宿主目录各一个自包含 zip：
该目录、它加载的游戏，以及下文的脚本。校验和在 `SHA256SUMS.txt`，每个 zip 的构建来源可用
`gh attestation verify <zip> -R minigame-labs/migo-examples` 验证。打包由
`scripts/package-release.sh` 完成，CI 在每次改动时都会跑一遍。

## 获取运行时

```bash
bash scripts/resolve-migo-artifact.sh android-aar android-java/libs/migo.aar
```

此命令从 `migo-version.txt` 指定的 release 中下载 `android-aar` 平台对应的资产,
并在写入目标路径前,将其与该 release 发布的 attestation 进行校验。

若要改用本地 Migo 检出而非 release:

```bash
MIGO_LOCAL_REPO=/path/to/migo \
  bash scripts/resolve-migo-artifact.sh android-aar android-java/libs/migo.aar
```

本地模式从该检出中解析 `platforms/android/dist/migo-<profile>-debug.aar`,
它由以下命令在该检出中构建:

```bash
bash scripts/build-aar.sh debug --product-profile <profile>
```

`resolve-migo-artifact.sh` 读取的环境变量:

| 变量 | 作用 |
|---|---|
| `MIGO_LOCAL_REPO` | 本地 Migo 检出路径;设置后切换到本地模式。 |
| `MIGO_PROFILE` | 两种模式下都生效的产品 profile(默认 `full`)。 |
| `MIGO_ARCH` | 为 `linux-sdk`、`windows-sdk` 和 `ohos-sdk` 选择的架构(默认 `x86_64`);`android-aar` 忽略此变量。 |
| `GITHUB_TOKEN` | 默认模式下,随 GitHub API/下载请求发送的 bearer token。 |

平台取值为 `android-aar`、`linux-sdk`、`windows-sdk`、`ohos-sdk` 和 `apple-sdk`。三个 SDK
平台各自按架构发布一个 tarball,没有通用包,`MIGO_ARCH` 就是在其中做选择;
`android-aar` 会忽略它,因为该 AAR 是多 ABI 的,由 Gradle 在设备上挑选对应的
`.so`。目标路径按平台不同:`android-aar` 写出单个 `.aar` 文件,其余三个 SDK
平台解包成一个供 `find_package(migo)` 读取的前缀目录。`apple-sdk` 是 iOS 与 macOS
共用的一个 Swift 包:解包成 Xcode 工程作为本地包添加的目录;本地模式下,在
`scripts/build-apple-sdk.sh` 组装好引擎后,直接链接到该检出的 `platforms/apple`。

## 不用 Gradle 的 Android 集成(NDK / C ABI)

`android-java/` 示例走的是 Java/Kotlin SDK。若要从原生代码嵌入 Migo,同一个
release 按 ABI 发布了 C ABI 包:

```bash
# v0.9.23 换成你想用的 tag —— 当前有哪些见 releases 页面。
curl -fsSLO https://github.com/minigame-labs/migo-runtime/releases/download/v0.9.23/migo-0.9.23-capi-android-arm64.tar.gz
tar xzf migo-0.9.23-capi-android-arm64.tar.gz
```

包内 `README.md` 写明了 NDK 消费者必须传的两个 CMake flag;缺了它们构建会失败,
而报错指向的位置与真正的原因无关。

## 联系方式

- 商业授权:licensing@minigame-labs.com
- 安全问题:见 [SECURITY.zh-CN.md](SECURITY.zh-CN.md)

## 许可证

见 [LICENSE](LICENSE)。
