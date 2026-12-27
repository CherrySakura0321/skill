# 版本与来源

- 核对日期为 2026-12-27，技能版本为 `1.0.1`。
- AndroidX Compose Material 3 稳定基线 `1.5.0`（发布提交 `919e948eaa351c590e7e6fc89d4014fad7a6e78c`，此前为稳定清单的固定源码）。 [发布说明](https://developer.android.com/jetpack/androidx/releases/compose-material3#1.5.0)
- 自 2026-12-17 起 `sources.json` 与 `sources-alpha.json` 都随 `androidx-main` 分支头推进，当前提交 `81a15b38f0c76e5c8f3c242ba72e4bcda1daaa32`。稳定基线为 `1.5.0`，预览版为 `1.6.0-alpha03`。 [AndroidX 固定源码](https://android.googlesource.com/platform/frameworks/support/+/81a15b38f0c76e5c8f3c242ba72e4bcda1daaa32/compose/material3/) · [alpha03 发布说明](https://developer.android.com/jetpack/androidx/releases/compose-material3#1.6.0-alpha03)
- Git blob 与 SHA-256 校验值见 [稳定版来源清单](sources.json) 和 [预览版来源清单](sources-alpha.json)。在线 API 参考可能包含更新版本，消费项目以实际构件和同版本源码为准。

已检查 Google Maven 的 Material 3 Android AAR Manifest、AAR metadata 和发布源码包，并核对 BOM `2026.11.01` 及其选中的 Compose UI `1.13.0` 的 compile SDK 要求。 [Material 3 1.5.0 模块元数据](https://dl.google.com/dl/android/maven2/androidx/compose/material3/material3-android/1.5.0/material3-android-1.5.0.module) · [BOM POM](https://dl.google.com/dl/android/maven2/androidx/compose/compose-bom/2026.11.01/compose-bom-2026.11.01.pom)

2026-12-22 刷新：两份清单全部 22 + 3 项来源在 `androidx-main` 当前提交 `4b2fdd84` 下重新抓取并校验 Git blob，稳定清单 5 项（`build.gradle`、`ListItem.kt`、`SearchBar.kt`、`BottomSheet.kt`、`ModalBottomSheet.kt`）、预览清单 0 项内容变化。自上次快照以来 `compose/material3/material3` 路径有 20 个提交（12-17 ~ 12-22），开发分支值得注意的变化（均未进入已发布版本，指南仍以 `1.5.0` 已发布签名为准）：`SearchBarScrollState` 新增 `overlappedFraction`；窗口尺寸改用 `LocalWindowInfo` 而非 `Configuration`；`IconButtonDefaults` 容器水平间距修复；`ComposeMaterial3Flags` 移除 BottomSheet、DraggableAnchors 与两个 TimePicker 相关特性开关；已发布库对齐 Compose `1.13.1`；BottomSheet 的 `predictiveBackProgress` 延迟到 graphicsLayer 读取。上述名称未出现在本技能参考文档中，无需改写指南正文。 [提交列表](https://github.com/androidx/androidx/commits/4b2fdd84264edf9e994c465d25f4532f0501d54a/compose/material3/material3)

2026-12-27 刷新：重新抓取两份清单的 25 项来源并对照固定提交的 Git blob。自上一快照起，仅 `SearchBar.kt` 内容变化。另核对已发布的 alpha03 Android AAR，其要求为 `minSdk 24`、`compileSdk 37.2` 与 AGP `9.4.0` 或更高。默认强调字阶的变化见 [迁移说明](migration.md)。 [Google Maven 构件](https://dl.google.com/dl/android/maven2/androidx/compose/material3/material3-android/1.6.0-alpha03/material3-android-1.6.0-alpha03.aar)

[同步状态页示例](../assets/ExpressiveSyncScreen.kt) 使用 Google Maven 上的 Material 3 `1.5.0`，已在独立 Android 消费模块通过 Debug 构建、AAR 元数据检查和 Lint。配置使用 AGP `9.5.1`、Compose Compiler 插件 `2.4.21` 和 `compileSdk 37`。设备上的交互、辅助功能和外观尚未运行验证。

## 更新参考资料

在维护仓库根目录，用固定提交下载源文件并验证 Git blob：

```bash
python scripts/fetch_sources.py --manifest skills/material3-expressive/references/sources.json --output .cache/material3-expressive-androidx-main
python scripts/fetch_sources.py --manifest skills/material3-expressive/references/sources-alpha.json --output .cache/material3-expressive-androidx-main-alpha
```

更换版本时，用 AndroidX 发布说明或 `androidx-main` 分支头确定提交，通过 `--ref` 指定该提交并写入新的缓存目录。核对发布构件、函数签名和注解后同步参考资料、示例和快照元数据。缓存和上游源码包留在维护环境。

AndroidX 源码采用 [Apache-2.0](../LICENSE-APACHE-2.0.txt)。本技能的整理文档和示例采用 [AGPL-3.0-or-later](../LICENSE.txt)。 [来源声明](../NOTICE.txt)
