# Liquid Glass UI 版本与来源

- 核对日期为 2026-12-27，技能版本为 `1.3.0`。
- 固定至 `bilalgursen/liquid-glass` 默认分支提交 `2107a389cc0afecacc98e94c3ebb935123eea4d9`，文档变更版为 `4.0.5`（2026-12-25）。上游无发布 tag，`package.json` 与 Registry JSON 均无版本字段。 [固定源码](https://github.com/bilalgursen/liquid-glass/tree/2107a389cc0afecacc98e94c3ebb935123eea4d9)
- 官方站点与注册表 [官方文档](https://liquidglass.onemorethink.dev/docs) · [中文文档](https://liquidglass.onemorethink.dev/zh/docs) · [Registry 索引](https://liquidglass.onemorethink.dev/r/registry.json)
- 来源文件、Git blob SHA、SHA-256 与对应参考文档映射见 [sources.json](sources.json)。

从 `eb79ea77` 到本轮提交共有 50 个提交。原 45 项来源中有 38 项变化，新增 Tab Bar 实现、动效、表面选择和自适应外观 4 项来源，共 49 项。在线注册表包含整包和 22 个单项；整包的 42 个文件与 22 个单项所附文件均逐一匹配固定提交的 Git blob。`GlassCounter` 随整包分发，`GlassCarousel` 需从源码目录复制。 [提交对比](https://github.com/bilalgursen/liquid-glass/compare/eb79ea775ff7f099145a2731c4468dc756337fbf...2107a389cc0afecacc98e94c3ebb935123eea4d9)

- `GlassTabBar` 提供悬浮导航和选中透镜。多数支持表面选择的控件默认使用 `hybrid`，卡片默认磨砂并适应背景。旧版玻璃外观可通过 `GlassSurfaceProvider surface="liquid"` 选回。Toast 使用卡片样式的边框，暗色浮层默认使用与控件接近的灰色。
- `GlassSelect` 支持长列表搜索、分组与无匹配提示。`GlassActionButton` 和 `GlassSlideToConfirm` 改用 UI SDK，安装时也需要 `@ui-sdk/core@0.1.0-beta.13` 与 `@ui-sdk/react@0.1.0-beta.13`。
- `Switch`、`Checkbox` 和 `RangeSlider` 在无 WebGL2 时提供 CSS 回退。部分组件改进玻璃完成绘制后的键盘焦点轮廓，按钮的相邻融合受对话框范围限制。

## 更新参考资料

在技能维护仓库根目录运行以下命令，将固定来源下载到新缓存目录并校验 Git blob：

```bash
python scripts/fetch_sources.py --manifest skills/liquid-glass-ui/references/sources.json --output .cache/liquid-glass-sources-2107a389
```

更新时可用 `--ref` 指定提交。核对注册表文件与依赖、组件导出、外观默认值及交互后，更新来源清单和对应参考文档。上游指南使用 `shadcn@4.24.1`。浏览器中仍需验证键盘、WebGL2 和 CSS 回退。

上游版权与组件归属见 [NOTICE.txt](../NOTICE.txt)，原项目采用 [MIT](../LICENSE-MIT.txt)，本仓库整理的技能采用 [AGPL-3.0-or-later](../LICENSE.txt)。
