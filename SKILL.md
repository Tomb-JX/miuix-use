---
name: miuix-use
description: "Use when building, refactoring, or reviewing Compose / Compose Multiplatform UI with the Miuix component library: setting up MiuixTheme, choosing basic or extended components, wiring glass surfaces and backdrop sampling, using Symbol icons, or implementing Miuix glass motion and popups. Triggers on Miuix imports, Miuix components, Miuix theme/colors/text styles, or Miuix glass UI."
---

# Miuix 组件库使用指南

本 Skill 只整理 Miuix 组件库自身的内容：官方文档（`https://compose-miuix-ui.github.io/miuix/zh_CN/`）中的模块、主题、颜色、文字样式、图标、基础/扩展/Glass 组件、弹层宿主与 Miuix 玻璃动效。**遇到 API 细节以当前项目依赖版本的源码与官方文档为准**（Miuix 仍属实验性，API 可能变化）。

## 先判断

- 项目使用 Miuix（`top.yukonga.miuix.kmp` 包的依赖或 import）→ 适用。
- 只是普通 Android/Material/Compose 项目 → 不适用。

## 接入顺序

1. **选模块并加依赖** → 读 `references/getting-started.md`
   - KMP 用无平台后缀坐标；Android 用 `-android` 后缀。
   - 常用：`miuix-ui`、`miuix-preference`、`miuix-icons-symbol`、`miuix-glass`（连带 `miuix-material`/`miuix-blur`/`miuix-squircle`）。
2. **配置主题**：`MiuixTheme(controller = remember { ThemeController(...) })`，需要时传入自定义 `textStyles`。
3. **确认弹层宿主**：`Overlay*`、`Window*` 与 `GlassDropdownPreference` 等依赖 `Scaffold` 内的 `MiuixPopupHost`，页面必须包在 `Scaffold` 中。
4. **选组件**：
   - 基础/布局/输入/弹层 → `references/components-basic.md`
   - 偏好设置行、下拉偏好、覆盖层菜单 → `references/components-preference.md`
   - 玻璃表面、玻璃栏、玻璃弹窗/弹层 → `references/components-glass.md`
   - 图标 → `references/icons.md`
   - 颜色/文字样式/主题模式 → `references/colors-textstyles.md`
   - Miuix 玻璃动效与转场 → `references/motion.md`
5. **避坑**：`references/troubleshooting.md`。

## 核心规则

- **颜色/文字**：只用 `MiuixTheme.colorScheme.*` 与 `MiuixTheme.textStyles.*`，不要硬编码颜色或 `MaterialTheme`。
- **弹层位置**：Overlay/Window 组件必须位于 `Scaffold` 内容中，否则 `MiuixPopupHost` 缺失（弹层不显示/崩溃）。
- **玻璃采样**：
  - 内容侧：`Modifier.matchParentSize().layerBackdrop(backdrop).background(...)`，再用外层 `glassPanel(...)` 叠加玻璃；采样内容必须不透明，且**不要采样玻璃自身或弹层 scrim**。
  - `GlassTopAppBar` 需要 `backdrop` 和 `progressiveBlur = true` 才有顶部渐进模糊与滚动渐显带。
- **图标**：统一用 `MiuixIcons.Symbol.*` + `Symbol(...)` 或 `toImageVector()`，不要混用 Material Icons。
- **玻璃可用性**：`miuix-blur` 在 Android 上 minSdk 33，低版本会回退不透明，不要假设所有设备都能模糊。
- **动效**：Miuix 的一镜到底/弹出转场由 `GlassMotion` 四条曲线（bounds / center / contentMaterial / iconMaterial）驱动，转场锚点使用真实布局 bounds。

## 按任务查表

| 任务 | 参考文件 |
| --- | --- |
| 加依赖、包名/坐标、最小接入 | `references/getting-started.md` |
| 主题模式、动态取色、颜色角色、文字样式 | `references/colors-textstyles.md` |
| Symbol 图标与权重 | `references/icons.md` |
| Button/TextField/Card/Scaffold/TopAppBar/NavigationBar/弹层等 | `references/components-basic.md` |
| ArrowPreference/下拉偏好/级联菜单 | `references/components-preference.md` |
| glassPanel / Modifier.glass / GlassTopAppBar / GlassNavigationBar / GlassDialog / GlassPopup | `references/components-glass.md` |
| GlassMotion 转场、圆角矩形展开、弹层弹出参数 | `references/motion.md` |
| 弹层不显示、玻璃发灰/模糊失效、标签被裁切等 | `references/troubleshooting.md` |

## 自检清单

- [ ] 未使用 `MaterialTheme`/硬编码颜色（除动态色与系统符号外）
- [ ] `MiuixPopupHost` 通过 `Scaffold` 可用，Overlay 组件在页面内容中
- [ ] 玻璃背景只采样不透明内容层，`layerBackdrop` 写在内容上
- [ ] `GlassTopAppBar` → `progressiveBlur`、`backdrop`、`isContentScrolled` 正确传入
- [ ] `GlassDropdownPreference` 的 `backdrop` 已在其宿主 `Box(Modifier.layerBackdrop(backdrop))` 中被使用
- [ ] 文字用 `MiuixTheme.textStyles`，颜色用 `MiuixTheme.colorScheme`
- [ ] 图标用 `MiuixIcons.Symbol`，`contentDescription` 齐全
- [ ] `miuix-blur` 在 Android 33 以下回退可用
