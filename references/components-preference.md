# 扩展组件（miuix-preference）

`miuix-preference` 提供设置页/偏好项组件、下拉偏好与菜单，共 16 个：

| 分类 | 组件 |
| --- | --- |
| 偏好项 | `ArrowPreference`、`SwitchPreference`、`CheckboxPreference`、`RadioButtonPreference`、`SliderPreference`、`RangeSliderPreference` |
| 下拉偏好（Overlay） | `OverlayDropdownPreference`、`OverlaySpinnerPreference`、`GlassDropdownPreference` |
| 下拉菜单（Overlay） | `OverlayDropdownMenu`、`OverlayIconDropdownMenu`、`OverlayIconCascadingDropdownMenu` |
| 下拉偏好（Window） | `WindowDropdownPreference`、`WindowSpinnerPreference` |
| 下拉菜单（Window） | `WindowDropdownMenu`、`WindowIconDropdownMenu`、`WindowIconCascadingDropdownMenu` |

> 注意：`Overlay*`/`Window*` 名称以当前版本为准；文档站「扩展组件 / Extended」页面列出 `ArrowPreference`、`SwitchPreference`、`CheckboxPreference`、`RadioButtonPreference`、`SliderPreference`、`RangeSliderPreference`、`GlassDropdownPreference`、`OverlayDropdownPreference`、`OverlaySpinnerPreference`、`OverlayDropdownMenu`、`OverlayIconDropdownMenu`、`OverlayIconCascadingDropdownMenu`、`WindowDropdownPreference`、`WindowSpinnerPreference`、`WindowDropdownMenu`、`WindowIconDropdownMenu`、`WindowIconCascadingDropdownMenu` 等。

## ArrowPreference（可点击行）

```kotlin
ArrowPreference(
    title = "外观",
    summary = "跟随系统、浅色或深色",
    onClick = { /* 打开二级页/弹窗 */ },
    enabled = true,
)
```

- 参数：`title`、`summary`（可空）、`enabled`（默认 true）、`onClick`；变体还支持 `holdDownState`、`showArrow`/`rightAction` 等（以源码为准）。
- 通常放在 `Card` 内（`Card` 自带白色容器与圆角），多个 `ArrowPreference` 垂直排列。

## SwitchPreference / CheckboxPreference / RadioButtonPreference

```kotlin
SwitchPreference(
    checked = enabled,
    onCheckedChange = { enabled = it },
    title = "启用服务",
    summary = "说明文字",
)
CheckboxPreference(checked = checked, onCheckedChange = { checked = it }, title = "选项")
RadioButtonPreference(selected = selected, onClick = { selected = true }, title = "单选")
```

- 选中颜色由组件 defaults 使用 `MiuixTheme.colorScheme.primary`；禁用态用 `disabled*` token。
- 上述 preference 一般直接放在 `Column` 或 `Card` 中。

## SliderPreference / RangeSliderPreference

```kotlin
SliderPreference(
    value = value,
    onValueChange = { value = it },
    title = "强度",
    summary = "当前：$value",
    valueRange = 0f..1f,
)
```

## DropdownPreference（下拉选择）

```kotlin
OverlayDropdownPreference(
    title = "外观",
    summary = "跟随系统、浅色或深色",
    items = listOf("跟随系统", "浅色", "深色"),
    selectedIndex = selected,
    onSelectedIndexChange = { selected = it },
    showValue = true, // 是否在右侧显示当前值（按版本参数名）
)
```

（`GlassDropdownPreference` 的使用与玻璃背景说明见 `components-glass.md`。）

- 参数通常：`title`、`summary`、`items: List<String>`、`selectedIndex`、`onSelectedIndexChange`；需要显示数值时用 `showValue`/`summary` 自行拼接。
- `OverlaySpinnerPreference` 与下拉类似，但交互是旋转/滚动选择项，适合数值/选项轮盘。
- 选中行会显示主色高亮/勾选标记（依组件实现）。

## 菜单（DropdownMenu / IconDropdownMenu / 级联菜单）

```kotlin
OverlayDropdownMenu(
    show = showMenu,
    onDismissRequest = { showMenu = false },
    items = listOf("复制", "删除"),
    anchorBounds = anchor.boundsInWindow(),
    onItemClick = { index -> /* ... */ },
)
```

- 锚点统一用 `boundsInWindow()` 获取（窗口坐标，弹层定位依赖窗口坐标系）。
- 图标菜单：`OverlayIconDropdownMenu`（带 icon 的菜单项）；级联菜单：`OverlayIconCascadingDropdownMenu`（多级列表），适合长列表/大屏。
- `Window*` 版本：用平台窗口弹出（桌面端更自然），不依赖 `MiuixPopupHost`；`Overlay*` 版本适合 Android 移动端。
- 弹层需位于 `Scaffold` 内（`MiuixPopupHost`）；菜单锚点需在锚点 `onGloballyPositioned` 中缓存 `boundsInWindow()`。

## 设置页组合建议（Miuix 风格）

```kotlin
Column(Modifier.verticalScroll(rememberScrollState())) {
    SmallTitle("外观")
    Card(Modifier.padding(horizontal = 16.dp)) {
        GlassDropdownPreference(
            title = "外观",
            summary = "跟随系统、浅色或深色",
            items = listOf("跟随系统", "浅色", "深色"),
            selectedIndex = modeIndex,
            onSelectedIndexChange = { modeIndex = it; onModeChange(it) },
            backdrop = backdrop, // 仅玻璃版需要
        )
    }
    SmallTitle("应用")
    Card(Modifier.padding(horizontal = 16.dp)) {
        ArrowPreference(title = "AI 配置", summary = "...", onClick = { onOpenAiConfig() })
        SwitchPreference(title = "启用", summary = "...", checked = on, onCheckedChange = { on = it })
    }
}
```

- 分组标题用 `SmallTitle`，多个设置项放入同一个 `Card` 容器；页面间距 12–16.dp 与 Miuix 卡片一致。
- 行内文案遵循 `title`（主文案）+ `summary`（次要说明，使用 `onSurfaceContainerVariant` 类 token）的两级结构。
- 偏好行点击整行触发，不要嵌套可点击区域；开关/单选的控件不额外加点击回调（由行组件统一处理）。
- 需要 Toast/提示时使用 `Snackbar`（`SnackbarHost`）或页面内提示，不要用原生 Toast 破坏风格一致性（如项目需要）。
