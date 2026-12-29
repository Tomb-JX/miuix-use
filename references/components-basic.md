# 基础组件（miuix-ui）

官方组件页：`docs/components/`，中文站 `https://compose-miuix-ui.github.io/miuix/zh_CN/components/`。下表是 `miuix-ui` 的 basic 组件，共 37 个；具体参数以对应版本源码/文档为准。

| 分类 | 组件 |
| --- | --- |
| 基础与布局 | `Scaffold`、`Surface`、`BasicComponent`、`Card`、`Divider`、`SmallTitle`、`TopAppBar`、`TabRow`、`BreadcrumbBar` |
| 文本与图标 | `Text`、`Icon`、`IconButton`、`FloatingActionButton`、`FloatingToolbar` |
| 按钮 | `Button`、`TextButton`（basic 下按钮类） |
| 输入 | `TextField`、`Switch`、`Checkbox`、`RadioButton`、`Slider`、`RangeSlider`、`NumberPicker` |
| 反馈 | `ProgressIndicator`、`Snackbar`、`Tooltip`、`Badge` |
| 容器与滚动 | `PullToRefresh`、`SearchBar`、`ColorPalette`、`ColorPicker` |
| 导航 | `NavigationBar`、`NavigationRail` |
| 弹层（Overlay） | `OverlayListPopup`、`OverlayCascadingListPopup`、`OverlayBottomSheet`、`OverlayDialog` |
| 弹层（Window） | `WindowListPopup`、`WindowCascadingListPopup`、`WindowBottomSheet`、`WindowDialog` |

## Scaffold / TopAppBar

```kotlin
Scaffold(
    topBar = {
        TopAppBar(
            title = "标题",
            navigationIcon = {
                IconButton(onClick = onBack) {
                    Icon(MiuixIcons.Symbol.Back.toImageVector(), contentDescription = "返回")
                }
            },
            actions = { /* ... */ },
        )
    },
    bottomBar = { /* NavigationBar */ },
) { padding ->
    Column(Modifier.padding(padding)) { /* 内容 */ }
}
```

- `Scaffold` 提供 `MiuixPopupHost`，Outlay*/Window* 弹层及下拉偏好的宿主依赖它；没有 `Scaffold` 页面时需自行用对应的 host 容器（不要在 `Scaffold` 外使用 `Overlay*`）。
- `TopAppBar` 与 `GlassTopAppBar` 的滚动行为通过 `scrollBehavior`（`TopAppBarScrollBehavior`）传递。
- `Overlay*` 适合移动端页面内弹窗；`Window*` 是独立平台窗口，桌面/大屏可用。

## Surface / Card

```kotlin
Surface(
    modifier = Modifier.fillMaxWidth(),
    shape = RoundedCornerShape(16.dp),
    color = MiuixTheme.colorScheme.surfaceContainer,
) { /* content */ }

Card(onClick = { /*...*/ }, modifier = Modifier.fillMaxWidth()) {
    Column(Modifier.padding(16.dp)) {
        Text("标题", style = MiuixTheme.textStyles.title4,
            color = MiuixTheme.colorScheme.onSurfaceContainer)
        Text("说明", style = MiuixTheme.textStyles.footnote2,
            color = MiuixTheme.colorScheme.onSurfaceContainerVariant)
    }
}
```

- `Card` 默认可点击重载带 `onClick`/`onLongPress`，默认 `cornerRadius = 16.dp`、`insideMargin = PaddingValues(0.dp)`，内容需要自己加内边距。
- 不要用 `Surface` 的 `shadowElevation` 做 Miuix 圆角（需要阴影用玻璃/形状对应 API）。
- `SmallTitle(text = "...")` 用于分组标题（对应 `textStyles.title4`，默认 `insideMargin = PaddingValues(horizontal = 16.dp, vertical = 12.dp)`）。
- `Divider()` 分隔线用 `MiuixTheme.colorScheme.dividerLine`。

## Button / TextButton

```kotlin
Button(onClick = { /*...*/ }) { Text("确定") }
Button(
    onClick = { /*...*/ },
    colors = ButtonDefaults.buttonColorsPrimary(),
) { Text("主要操作", style = MiuixTheme.textStyles.button) }
TextButton(onClick = { /*...*/ }) { Text("取消") }
```

- `Button` 默认颜色：`color = secondaryVariant`、`contentColor = onSecondaryVariant`、禁用色 `disabledSecondaryVariant`/`disabledOnSecondaryVariant`；主要操作用 `ButtonDefaults.buttonColorsPrimary()` 或自行传 `primary`/`onPrimary`；危险操作用 `ButtonDefaults.buttonColors(color = error, contentColor = onError)`。
- 默认尺寸/内边距见 `ButtonDefaults`（`MinWidth = 58.dp`、`MinHeight = 40.dp`、`CornerRadius = 16.dp`、`InsideMargin = PaddingValues(16.dp, 13.dp)`）；文本样式属性是 `textStyle = MiuixTheme.textStyles.button`。
- `TextButton` 用于对话框的次要操作/行内操作。

## TextField（新 TextFieldState API）

```kotlin
val state = rememberTextFieldState()
TextField(
    state = state,
    label = "名称",
    onValueChange = { /* 如需要 */ },
    useLabelAsPlaceholder = true,   // 空值时 label 占位显示，避免残留
    singleLine = true,
)
```

- 文档推荐使用 `TextFieldState`（`rememberTextFieldState`）而非旧 `value/onValueChange` 方式。
- 占位符残留问题：设置 `useLabelAsPlaceholder = true`。
- `TextFieldDefaults` 提供默认颜色/尺寸；`TextFieldDefaults.textFieldColors(backgroundColor = ..., labelColor = ..., ...)` 可定制，默认背景 `secondaryVariant`，label 用 `secondaryVariant` 或 `onSurfaceContainerVariant` 类 token，不对就查源码默认值。
- `label` 为可空字符串；`supportingMessage` 显示辅助文本/错误提示；密码输入可设置 `visualTransformation` 与尾部图标（尾部图标放在 `trailingIcon`/`trailing` 参数，按源码为准）。

## Switch / Checkbox / RadioButton / Slider

- `Switch(checked = ..., onCheckedChange = ...)`，颜色默认 `primary` / `surfaceContainerVariant` 等由 defaults 提供，选中态用 `primary`。
- `Checkbox(checked, onCheckedChange)`、`RadioButton(selected, onClick)` 放进偏好行时通常由 `CheckboxPreference`/`RadioButtonPreference` 组合（见 `components-preference.md`）。
- `Slider(value, onValueChange = ..., valueRange = 0f..1f)`；`RangeSlider` 同理；配合 `SliderDefaults` 调整颜色。
- `NumberPicker` 用于滚轮数字选择。

## Text / Icon

```kotlin
Text(
    text = "正文",
    style = MiuixTheme.textStyles.main,
    color = MiuixTheme.colorScheme.onBackground,
)
Icon(
    imageVector = MiuixIcons.Symbol.Add.toImageVector(),
    contentDescription = "添加",
    tint = MiuixTheme.colorScheme.onSurface,
)
```

- 文本默认样式 `TextDefaults.TextStyle = MiuixTheme.textStyles.body2`；颜色默认取 `LocalContentColor`，需要显式传 `MiuixTheme.colorScheme.*`。
- 图标统一用 `MiuixIcons.Symbol` 转换为 `ImageVector`/`Symbol`，见 `icons.md`。

## 导航

```kotlin
NavigationBar {
    items.forEachIndexed { index, item ->
        NavigationBarItem(
            selected = selectedIndex == index,
            onClick = { onSelect(index) },
            icon = { Icon(item.icon, contentDescription = item.label) },
            label = { Text(item.label) },
        )
    }
}
```

- `NavigationBar` 用于底部导航；`NavigationRail` 用于大屏/横屏侧边导航。
- 导航项文字样式用 `MiuixTheme.textStyles`，选中态/未选中态颜色用 defaults 或 `primary`/`onSurfaceVariant`。
- 玻璃版本见 `components-glass.md` 的 `GlassNavigationBar` / `GlassNavigationRail`。

## 弹层：Overlay* 与 Window*

| 弹层 | 说明 |
| --- | --- |
| `OverlayDialog` | 应用内居中对话框；参数 `show`/`title`/`summary`/`onDismissRequest`/`content`；放在 `Scaffold` 内容层中，并可使用 `renderInRootScaffold = false` 渲染到页面层级 |
| `OverlayBottomSheet` | 底部抽屉，参数同上 |
| `OverlayListPopup` | 锚点处列表弹窗，`show`/`onDismissRequest`/`items`/`anchorBounds`（使用 `boundsInWindow()`）/`popupPositionProvider` |
| `OverlayCascadingListPopup` | 多级级联列表弹窗 |
| `WindowDialog`/`WindowBottomSheet`/`WindowListPopup`/`WindowCascadingListPopup` | 平台窗口实现，不依赖 `MiuixPopupHost` |

```kotlin
OverlayDialog(
    show = showDialog,
    onDismissRequest = { showDialog = false },
    title = "删除确认",
    summary = "此操作不可撤销",
    renderInRootScaffold = false,
) {
    Row(horizontalArrangement = Arrangement.spacedBy(12.dp)) {
        TextButton(onClick = { showDialog = false }, modifier = Modifier.weight(1f)) { Text("取消") }
        Button(
            onClick = { onConfirm() },
            colors = ButtonDefaults.buttonColors(
                color = MiuixTheme.colorScheme.error,
                contentColor = MiuixTheme.colorScheme.onError,
            ),
            modifier = Modifier.weight(1f),
        ) { Text("删除") }
    }
}
```

- 对话框渲染层级优先 `Scaffold` 内容内部；`OverlayDialog` 与页面滚动/玻璃叠加时，放在页面内容 Composable 内并关闭 `renderInRootScaffold`（渲染在页面图层附近）。
- `OverlayListPopup` 锚点使用 `anchorBounds = anchor.boundsInWindow()`，不是 `boundsInRoot()`（窗口坐标）。`GlassPopup` 使用 `boundsInWindow()`。
- 弹层内容 `Modifier` 按源码要求设置（部分组件内建 `Modifier` 约束，不要重复 `fillMaxSize` 破坏测量）。

## 其他基础组件

- `PullToRefresh`：下拉刷新容器，状态用 `PullToRefreshState`，包裹 `LazyColumn` 等可滚动内容。
- `SearchBar`：搜索输入条，可与 `TextField` 配置一致；大屏/搜索浮层有 `GlassSearchOverlay`（玻璃版）。
- `ColorPalette` / `ColorPicker`：颜色选择（主题/Markdown 等场景）。
- `FloatingActionButton` / `FloatingToolbar`：浮动操作按钮与浮动工具栏；玻璃版本见 `Glass*`。
- `Badge` / `Tooltip` / `Snackbar` / `ProgressIndicator`：反馈类组件，颜色与圆角统一走 `MiuixTheme` 与 defaults。
- `TabRow`：标签页头；内容可用 `Pager` 或自定义状态切换。
- `BreadcrumbBar`：面包屑导航（大屏/详情页层级）。
- `BasicComponent`：自定义布局基础组件，用于 start/title/summary/end 的自定义行结构；其内部采用自定义 `Layout` 测量（不要改成简单 `Row + weight`）。
