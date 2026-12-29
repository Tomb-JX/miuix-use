# 玻璃组件与材质（miuix-glass / miuix-material / miuix-blur）

官方文档「Glass」与组件页「Glass Components」。玻璃是 Miuix 的视觉核心，依赖中层的模糊栈（`miuix-blur`，Android minSdk 33）与材质模块（`miuix-material`）。在 API 33 以下或无法采样背景时，玻璃组件会自动回退不透明表面。

## Glass 组件清单

共 17 个（`miuix-glass` 的 `glass/` 包）：

| 组件 | 说明 |
| --- | --- |
| `GlassIconButton` | 圆形玻璃图标按钮（默认 44.dp，`GlassShape(size/2)`） |
| `GlassFloatingActionButton` | 玻璃浮动按钮 |
| `GlassFloatingToolbar` | 玻璃浮动工具栏 |
| `GlassTopAppBar` | 玻璃顶部栏，含滚动渐显模糊带与按钮渐隐 |
| `GlassNavigationBar` | 玻璃底部导航栏（胶囊容器 + 指示器） |
| `GlassNavigationRail` | 玻璃侧边导航栏 |
| `GlassSearchOverlay` | 玻璃搜索浮层 |
| `GlassTabRow` | 玻璃标签栏 |
| `GlassTransformPopup` | 一镜到底动画弹层（锚点矩形展开/收起） |
| `GlassPopup` | 锚点弹出的玻璃菜单/面板 |
| `GlassSecondaryPopup` | 次级玻璃弹层 |
| `GlassDropdownPopup` | 玻璃下拉选择弹层 |
| `GlassDropdownPreference` | 偏好行下拉（触发玻璃下拉弹层） |
| `GlassDialog` | 玻璃对话框 |
| `GlassDialogButton` | 玻璃对话框按钮 |
| `GlassBottomSheet` | 玻璃底部抽屉 |
| `GlassCard` | 玻璃卡片 |

另有两个锚点：`GlassTransformPopup` 与 `GlassTopAppBar` 的玻璃按钮，是 `GlassIconButton` 的典型宿主。

## 背景采样 Backdrop（核心）

玻璃必须采样「背后的不透明内容」，不能采样自身或弹层遮罩：

```kotlin
@Composable
fun GlassPage() {
    val backdrop = rememberLayerBackdrop()

    Box(Modifier.fillMaxSize()) {
        // 1. 内容层：不透明背景 + 实际页面内容，并记录到 backdrop
        Box(
            Modifier
                .matchParentSize()
                .layerBackdrop(backdrop)
                .background(MiuixTheme.colorScheme.surface)
        ) {
            Column {
                // 这里的页面内容会被玻璃采样
            }
        }

        // 2. 玻璃层放在内容层外部（兄弟节点）
        Box(
            Modifier
                .fillMaxWidth()
                .glassPanel(
                    backdrop = backdrop,
                    shape = GlassShape(24.dp),
                    style = GlassDefaults.style(isDark = MiuixTheme.isDark),
                    material = GlassMaterials.puredThinGlass(isDark = MiuixTheme.isDark),
                    stroke = GlassEdgeStrokes.forTheme(isDark = MiuixTheme.isDark),
                )
        ) { /* 玻璃表面上的内容 */ }
    }
}
```

要点：

- `layerBackdrop(backdrop)` 写在**内容侧**，玻璃面板用同一个 `backdrop` 放在内容之外。
- 内容层必须最终不透明（例如 `background(surface)`）；只靠半透明/渐变背景时采样会透且发灰。
- 弹层的 `MiuixPopupHost`/scrim 通常应位于 backdrop 记录层之外（不要把弹层本身采样进去）。
- `GlassTopAppBar` 的 `backdrop` 也要由页面内容层提供；它只对玻璃带下方被采样的内容做模糊。
- 玻璃面板尺寸和形状由调用方决定，`shot` 的模糊不会改变布局测量。

## 材质 API

### glassPanel / Modifier.glass

```kotlin
Modifier.glassPanel(
    backdrop = backdrop,
    shape = GlassShape(24.dp),                 // 形状：GlassShape(radius) / RoundedCornerShape
    style = GlassDefaults.style(isDark),       // 视觉风格（黑白主题）
    material = GlassMaterials.puredThinGlass(isDark),
    stroke = GlassEdgeStrokes.forTheme(isDark),// 边缘描边
    shadow = GlassShadowPresets.Lighter,       // 阴影预设，可空
    fallback = ...,                            // 背景不可用时的回退 Surface 样式
    shading = true,
    enabled = true,
)
```

- `glassPanel` 是叠加在内容上的玻璃面包装；`Modifier.glass` 用在已有的 Composable 上把其背景替换为玻璃，并需配合 `contentBlendMode`/`tint`/`material` 等参数。
- `glassSurface(backdrop, visuals = GlassPopupDefaults.visuals(), cornerRadius = 24.dp)`：给普通弹层内容加玻璃圆角背景（`GlassPopup`/`GlassDialog` 内部使用）。
- 常用材质：`GlassMaterials.puredThinGlass(isDark)`（薄玻璃，默认）、`GlassMaterials.puredRegularGlass(...)`、`GlassMaterials.puredThickGlass(...)`、`GlassMaterials.popupViewGlass(...)`、`GlassMaterials.dialogGlass(...)`、`GlassMaterials.actionBarMask(...)`。
- 预设阴影：`GlassShadowPresets.Floating`（浮动）、`Lighter`（轻）；描边：`GlassEdgeStrokes.forTheme(isDark)`（中/强）或 `GlassEdgeStrokes.None`。
- `Mi​uixTheme` 决定 `isDark`；不要在玻璃 API 里硬编码颜色。

### GlassTopAppBar

```kotlin
GlassTopAppBar(
    title = "页面标题",
    isContentScrolled = scrollState.value > 0, // 或 derivedStateOf
    backdrop = backdrop,
    progressiveBlur = true,                    // 开启顶部渐进模糊带与按钮渐显
    scrollBehavior = null,
    navigationIcon = {
        if (onBack != null) {
            GlassIconButton(onClick = onBack, backdrop = backdrop) {
                Icon(MiuixIcons.Symbol.Back.toImageVector(), contentDescription = "返回",
                    tint = MiuixTheme.colorScheme.onSurface)
            }
        }
    },
    actions = { /* GlassIconButton ... */ },
)
```

- 文档建议：`GlassTopAppBar` 必须传 `progressiveBlur = true` 才有顶部模糊区渐显效果；默认 `false` 只是纯透明顶栏。
- 按钮在 `GlassTopAppBar` 内有独立的渐隐/显隐：未滚动时透明无底色（与顶栏融为一体），滚动后带玻璃底。如需单独使用 `GlassIconButton`（不在顶栏内），自行给 `backdrop`，否则没有玻璃采样。
- 按钮尺寸默认 `GlassTopAppBarDefaults.ButtonSize = 44.dp`，图标默认 `IconSize = 24.dp`；按钮间距 `ButtonSpacing = 8.dp`、按钮内边距 `ButtonContentPadding = PaddingValues(10.dp)`；`expandable` 为 true 时显示更多按钮。
- `bandOverhang` 控制模糊带向下延伸；`bandFadeStart` 控制底部渐隐起点。
- 顶栏高度不带系统栏（不由组件加状态栏 padding），需要 `Modifier.statusBarsPadding()` 或放在 `Scaffold` 顶栏位置。

### GlassIconButton

```kotlin
GlassIconButton(
    onClick = { /*...*/ },
    backdrop = backdrop,          // 顶栏内可继承；独立使用必须给
    size = 44.dp,
) {
    Icon(MiuixIcons.Symbol.Add.toImageVector(), contentDescription = "添加",
        tint = MiuixTheme.colorScheme.onSurface)
}
```

- `GlassIconButton` 默认尺寸 44.dp、`GlassShape(size/2)`，无独立最小触控目标（由外层保证可点区域）。
- 状态：`enabled`、`surfaceAlpha`、`shadow`、`fallback`、`borderWidth`、`tint` 等；禁用态用 `disabledOnSurface`/`onSurfaceVariant` 类颜色。

### GlassNavigationBar

```kotlin
GlassNavigationBar(
    items = listOf(
        GlassNavigationItem(icon = MiuixIcons.Symbol.Community.toImageVector(),
            label = "动态", contentDescription = "动态"),
        GlassNavigationItem(icon = MiuixIcons.Symbol.AiWriting.toImageVector(),
            label = "AI 分析", contentDescription = "AI 分析"),
    ),
    selectedIndex = index,
    onSelect = { index = it },
    backdrop = backdrop,
    // visible = true,          // 是否显示
    // modifier = Modifier.padding(horizontal = 16.dp),
    // trailingAction = { GlassIconButton(...) { Icon(Add...) } }, // 可选新按钮
)
```

- 默认值：`Height = 54.dp`、`ItemHeight = 46.dp`、`ContentPaddingHorizontal = 8.dp`、`ContentPaddingBottom = 6.dp`、`IndicatorOverhang = 5.dp`、`IndicatorPaddingVertical = 3.dp`；圆角为胶囊（形状 S 号 `GlassNavigationBarDefaults.ContentShape`）。
- 导航栏默认包含底部导航栏 insets 处理（`navigationBarPadding` 默认 `WindowInsets.navigationBars`），可通过参数关闭/替换。
- 标签最多两行（`maxLines = 2`），长文案会被截断，避免过长标签；`contentDescription` 用于无障碍，不传时仅省略语义。
- `GlassNavigationItem` 字段：`icon`、`label`、`enabled`、`contentDescription`、`selectedNestedIcon` 等（文档版本可能新增）。
- `GlassNavigationRail` 用于大屏/横屏左侧导航，参数与 Bar 类似；`items` 需 `GlassNavigationItem`。

### GlassPopup / GlassDropdownPopup / GlassTransformPopup

```kotlin
val anchorBounds = remember { mutableStateOf<Rect?>(null) }
Box {
    Button(onClick = { show = true }, modifier = Modifier.onGloballyPositioned {
        anchorBounds.value = it.boundsInWindow()   // 窗口坐标
    }) { Text("打开") }

    GlassPopup(
        show = show,
        onDismissRequest = { show = false },
        anchorBounds = anchorBounds.value,
        backdrop = backdrop,
        // direction / offset / popupPositionProvider ...
    ) {
        // 玻璃面板内容（GlassIconButton / GlassPopupItem 等）
    }
}
```

- 弹层应放在 `Box` 末尾（后绘制，不会被内容盖住）；不要用 `if (show)` 在外部包裹 `GlassPopup`，由组件的 `show` 负责显示/隐藏（否则退出动画丢失）。
- 锚点使用 `anchorBounds`（`boundsInWindow()` 得到的 `Rect`）——这是 Miuix Popup 的标准用法。
- `GlassPopupItem(text, summary, icon, selected, showArrow, enabled, onClick)`：菜单项子组件；`GlassDropdownPopup` 用于下拉选项；`GlassSecondaryPopup` 用于次级弹层。
- `GlassTransformPopup` 是 Miuix 一镜到底弹层基元：从锚点矩形展开为全屏内容，使用 `GlassMotion` 四条曲线；实现细节与参数见 `motion.md`。
- `GlassDropdownPreference`（在 `miuix-preference`）在偏好行点击时弹出玻璃下拉；参数：`title`、`summary`、`items`、`selectedIndex`、`onSelectedIndexChange`、`backdrop`；**必须**给它宿主内容的 `backdrop`，且推荐在页面内容外层记录（与页面玻璃同一层或单独一层），下拉弹层本身也依赖 `MiuixPopupHost`。

### GlassDialog / GlassBottomSheet / GlassDialogButton

```kotlin
GlassDialog(
    show = showDialog,
    onDismissRequest = { showDialog = false },
    title = "标题",
    summary = "说明",
    buttons = {
        GlassDialogButton("取消", onClick = { showDialog = false })
        GlassDialogButton("确定", primary = true, onClick = { /*...*/ })
    },
) { /* 可选额外内容 */ }
```

- `GlassDialog` 是圆角玻璃对话框（`GlassDialogSurface` 为底层）；参数含 `title`/`summary`/`buttons`/`content`/`show`/`onDismissRequest`/`backdrop` 等（以源码为准）。`buttons` 里放 `GlassDialogButton`（支持 `primary`/`danger`/`enabled`）。
- `GlassBottomSheet` 是玻璃底部抽屉，`show`/`onDismissRequest`/`backdrop`/`content`；`GlassModalBottomSheet` 为无玻璃模态版本。
- 玻璃弹层依赖 `MiuixPopupHost`（由 `Scaffold` 提供），弹层内容放在页面 `Scaffold` 内。

## 回退与限制

- `miuix-blur` 在 Android 上最低 33；`miuix-glass` 目标 24，但 API 33 以下走 `fallback` Surface（不透明）。模拟器/低端机可能禁用模糊，同样回退。
- `fallback` 参数可自定义回退外观（默认使用 `GlassDefaults.fallback` 一类 Surface）。
- `enabled = false` 可强制关闭玻璃采样，仅做普通圆角背景。
- 不要假设“玻璃一定模糊”：在没有背景采样（backdrop 未记录/内容没有不透明背景）时，玻璃会显示为半透明纯色。
- 玻璃不是性能免费项：滚动列表里避免大量独立玻璃面板，优先一个外层容器；模糊依赖每帧采样，复杂层级会掉帧。
