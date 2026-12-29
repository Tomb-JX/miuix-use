# 图标（Symbol）

Miuix 使用 `miuix-icons-symbol` 模块提供的可变 Symbol 图标集，统一入口为 `MiuixIcons.Symbol`。

## 依赖与访问

```kotlin
import top.yukonga.miuix.kmp.icon.MiuixIcons
import top.yukonga.miuix.kmp.icon.Symbol
import top.yukonga.miuix.kmp.icon.SymbolWeights
```

图标常量位于 `top.yukonga.miuix.kmp.symbol.*`，通过 `MiuixIcons.Symbol.<Name>` 访问，例如：

```kotlin
MiuixIcons.Symbol.Search
MiuixIcons.Symbol.Back
MiuixIcons.Symbol.Add
MiuixIcons.Symbol.Settings
MiuixIcons.Symbol.AiWriting
MiuixIcons.Symbol.ArrowRight
```

具体可用名称以依赖版本的源码/图标目录为准。

## 在 Compose 中使用

```kotlin
// 1) 直接使用 Symbol 组件（可变字重 Vector，color/tint 用 MiuixTheme 颜色）
Symbol(
    symbol = MiuixIcons.Symbol.Search,
    contentDescription = "搜索",
    modifier = Modifier.size(24.dp),
    tint = MiuixTheme.colorScheme.onSurface,
    weight = SymbolWeights.Medium,
)

// 2) 转成 ImageVector 再用 Icon（适合放进 Icon 参数位置，如按钮/导航项）
Icon(
    imageVector = MiuixIcons.Symbol.ArrowRight.toImageVector(),
    contentDescription = "下一步",
    tint = MiuixTheme.colorScheme.onSurface,
)

// 3) 需要 SymbolPainter 时缓存 painter
val painter = rememberSymbolPainter(
    symbol = MiuixIcons.Symbol.Settings,
    weight = 420f,
)
Icon(painter, contentDescription = "设置")
```

- `Symbol` 组件：`symbol` 必填，`contentDescription` 用于无障碍；`weight` 可传 `Float`（默认 330f）或 `FontWeight`；`tint` 默认 `LocalContentColor`，需用 `MiuixTheme.colorScheme.*` 指定合适颜色（如下拉/按钮内的 `onSurfaceVariant`、`primary` 等）。
- `toImageVector(weight = SymbolWeights.Regular)`：把 Symbol 转 `ImageVector`，便于 `Icon` 使用；`contentDescription` 在 `Icon` 上传。
- `rememberSymbolPainter(symbol, weight = 330f, autoMirror = false)`：适合需要 painter 的场景。
- `SymbolPainter` 额外支持 `contentColor`（由 `LocalContentColor` 或 `tintable` 图标着色）。

## 字重（Variable Font Weight）

`SymbolWeights` 预设（数值越大线条越粗）：

| 常量 | 数值 |
| --- | --- |
| `Min` | 150f |
| `Light` | 250f |
| `Normal` | 305f |
| `Regular` | 330f |
| `Medium` | 430f |
| `Demibold` | 500f |
| `Max` | 700f |

- 正文/工具栏图标通常用默认 `Regular` 或 `Medium`；选中态可加粗，未选中可减细。
- `WeightOverride` 的值优先于基础字重，可设置任意 150–700 之间的数值。
- 支持 `SymbolPainter(symbol, contentColor = ...)` 以及 `tintable = true` 的图标着色方式。

## 规范

- 统一从 `MiuixIcons.Symbol` 取图标，不混用 `Icons.Default`/`Icons.Filled`（Material Icons）。
- 始终提供有意义的 `contentDescription`；装饰性图标传 `null`。
- 常规尺寸 24.dp（按钮内依 `IconButtonDefaults`/`GlassIconButton` 默认尺寸），描边粗细通过 weight 控制，颜色使用 `MiuixTheme.colorScheme.*`。
- 图标文件位于 `miuix-icons-symbol/src/commonMain/kotlin/top/yukonga/miuix/kmp/icon/symbol/`，新增文件每个 symbol 一个文件。
