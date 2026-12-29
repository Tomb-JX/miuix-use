# 常见问题（仅 Miuix 组件库相关）

## 弹层不显示 / 点击无反应

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `OverlayDialog`/`OverlayBottomSheet`/`OverlayListPopup` 不出现 | 页面没有 `Scaffold`，`MiuixPopupHost` 不存在 | 页面必须放在 `Scaffold` 内（或手动放置 `MiuixPopupHost`） |
| 对话框被页面内容盖住/看不到 | 默认 `renderInRootScaffold = true` 在根宿主渲染层级不对 | 把弹窗声明放在页面内容 Composable 中并传 `renderInRootScaffold = false`，或调整宿主位置 |
| `GlassDropdownPreference` 弹出后空白/位置不对 | 缺 `backdrop`、`backdrop` 记录的内容在弹层 host 内被循环采样，或宿主层未记录 | 给 `backdrop` 并在页面内容层（不透明）上使用 `Modifier.layerBackdrop(backdrop)`；确保弹层 host/scrim 不在采样层内 |
| `GlassPopup` 点击后消失或被遮挡 | 弹层不在 `Box` 最后、或在 `if (show)` 内包裹导致退出动画丢失 | 放 `Box` 末尾，用组件的 `show` 参数控制显示 |
| 弹层位置偏移 | 锚点用了 `boundsInRoot()` 而弹层期望窗口坐标 | 弹层类用 `anchor.boundsInWindow()` |

## 玻璃效果异常

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 玻璃发灰/没有模糊 | 采样内容不是不透明背景（只采样了透明/渐变层），或内容层未加 `layerBackdrop` | 内容侧 `Modifier.matchParentSize().layerBackdrop(backdrop).background(MiuixTheme.colorScheme.surface)`，玻璃放内容层外部 |
| 玻璃采样到弹层本身/闪烁 | 采样层包含了 `MiuixPopupHost`/scrim 或玻璃自身 | 把 backdrop 记录放在页面内容层；弹层在另一层（不参与采样） |
| `GlassTopAppBar` 没有滚动模糊带 | `progressiveBlur = false`（默认），或未传 `backdrop`/`isContentScrolled` 一直为 false | 设 `progressiveBlur = true`，`isContentScrolled` 由滚动状态驱动，`backdrop` 从内容层传入 |
| 顶部栏按钮一直有玻璃底色 | `GlassTopAppBar` 内按钮的渐隐由滚动驱动，未滚动时应透明；调用方传了独立 backdrop 会破坏该联动 | 按钮在 `GlassTopAppBar` 内不要额外传 backdrop（由顶栏提供） |
| Android 低版本/模拟器无模糊 | `miuix-blur` 需要 Android 13（API 33）以上；miuix-glass 在低版本或采样不可用时回退不透明 | 使用默认 `fallback` 或自定义 `fallback` Surface；不要假设一定有模糊 |
| 玻璃区域滚动掉帧 | 每帧对大面积玻璃做采样，列表内多处独立玻璃 | 用外层单一玻璃容器；滚动时只让顶栏玻璃带变化（`isContentScrolled` 驱动），列表项用普通 `Card` |

## TextField / 文本

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 输入后 `label` 与占位文字重叠/残留 | 使用了短 `TextField` 的默认 `label` 行为 | 传 `useLabelAsPlaceholder = true`（空值显示 label，输入后由 label 上浮或按 Miuix 规则隐藏） |
| 文本颜色与背景不一致 | 硬编码了颜色或用了 `MaterialTheme` | 用 `MiuixTheme.colorScheme.onBackground/onSurface*/onSecondaryVariant` 等 token |
| 自定义字体不生效 | 只设置了 `fontFamily` 但未覆盖 `textStyles` | 用 `defaultTextStyles().copy(...)` 并传入 `MiuixTheme(textStyles = ...)`；组件默认样式来自 `MiuixTheme.textStyles` |

## 图标

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 图标大小/线宽与其他图标不一致 | 用了 Material Icons 或未传 weight | 统一 `MiuixIcons.Symbol`，按 `SymbolWeights` 选择（Regular/Medium），不要混用 `Icons.Default` |
| `contentDescription` 缺失导致无障碍警告 | 未传 | 每个 `Symbol`/`Icon`/`GlassIconButton` 内 Icon 传有意义的 `contentDescription` |

## 主题与颜色

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 动态取色下白卡片变彩色 | `surfaceContainer` 等被动态色替换，属正常动态取色行为 | 若需固定背景，使用自定义 `lightColors/darkColors` 或关闭动态取色模式（`Light`/`Dark`/`System`） |
| 深色/浅色切换不生效，或 OriginOS 强制深色 | 系统深色模式覆盖 | 用 `ColorSchemeMode.Light/Dark` 控制；Android 上可加 `<meta-data android:name="android.vivo_nightmode_support" android:value="false" />` |
| 标题/状态栏被挖孔遮挡 | 顶部栏未处理状态栏/挖孔 insets | 用 `Scaffold`/`GlassTopAppBar` 内置的 `ProvideDisplayCutoutFix`（默认开启），或自行 `statusBarsPadding()`/`WindowInsets.displayCutout` |

## 布局与组件

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `BasicComponent` 改为 `Row + weight` 后文字竖排/溢出崩坏 | 它用自定义 `Layout` 做 2:5:3 固有测量 | 保持其内部自定义 Layout，不要用简单 Row 重写 |
| 无 `Scaffold` 使用顶部栏导致内容被状态栏盖住 | 顶栏不加系统栏 inset | 用 `Scaffold(topBar = ...)` 或给顶部 `Modifier.statusBarsPadding()` |
| 下拉偏好选中项不更新 | `selectedIndex` 未回写或 `onSelectedIndexChange` 未更新状态 | 单选值需状态提升（`mutableStateOf`），并在 `onSelectedIndexChange` 里写入 |
