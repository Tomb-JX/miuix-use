# 快速开始与模块

来源：Miuix 官方文档（Getting Started / Theme / Colors / Text Styles / Icons / Glass / Blur / Squircle / Multiplatform / Best Practices）。

## 模块清单

| 模块 | 作用 | 备注 |
| --- | --- | --- |
| `miuix-core` | 工具 + `MiuixIcons` 基类 | 被 `ui` 与 `icons` 依赖 |
| `miuix-ui` | 主 UI 库（基础组件、Overlay 弹层、导航、主题） | 必选 |
| `miuix-preference` | Preference 行、下拉偏好、菜单/级联菜单、Popup 基元 | 需要设置页时使用 |
| `miuix-icons-symbol` | 可变 Symbol 图标集 `MiuixIcons.Symbol` | 与 `ui` 配合 |
| `miuix-material` | 渲染基元与材质（`RuntimeShader`、`EdgeStroke`、`GlassStyle`、AGSL 着色器） | 玻璃依赖 |
| `miuix-blur` | 背景采样与模糊栈 | **Android minSdk 33** |
| `miuix-squircle` | 方圆角形状 | 玻璃依赖 |
| `miuix-glass` | 玻璃表面与 Glass 组件 | 目标 24，API 33 以下回退不透明 |
| `miuix-nav` | 导航运行时（依赖 `miuix-squircle`） | |
| `miuix-window` | 桌面窗口与标题栏样式 | Desktop JVM |

## 依赖坐标

KMP 使用不带平台后缀的坐标；Android 工程使用 `-android` 后缀（版本以项目 catalog 为准，例如 `0.9.5-rc06`）：

```kotlin
// KMP commonMain
implementation("top.yukonga.miuix.kmp:miuix-ui:0.9.5-rc06")
implementation("top.yukonga.miuix.kmp:miuix-preference:0.9.5-rc06")
implementation("top.yukonga.miuix.kmp:miuix-icons-symbol:0.9.5-rc06")
implementation("top.yukonga.miuix.kmp:miuix-glass:0.9.5-rc06")

// Android
implementation("top.yukonga.miuix.kmp:miuix-ui-android:0.9.5-rc06")
implementation("top.yukonga.miuix.kmp:miuix-preference-android:0.9.5-rc06")
implementation("top.yukonga.miuix.kmp:miuix-icons-symbol-android:0.9.5-rc06")
implementation("top.yukonga.miuix.kmp:miuix-glass-android:0.9.5-rc06")
```

- KMP 多平台共用 `commonMain` 代码，平台专属代码放对应 source set。
- `miuix-blur` 在 Android 上要求 `minSdk = 33`。
- 需要 `EdgeStroke`/材质基元时可用 `miuix-material`；需要方圆角时可用 `miuix-squircle`。

## 最快接入

```kotlin
@Composable
fun App() {
    // ColorSchemeMode.System / Light / Dark / MonetSystem / MonetLight / MonetDark
    val controller = remember { ThemeController(ColorSchemeMode.System) }

    MiuixTheme(controller = controller) {
        // 页面必须包在 Scaffold 中，MiuixPopupHost 才能工作
        Scaffold {
            Text(
                text = "Hello Miuix",
                style = MiuixTheme.textStyles.main,
                color = MiuixTheme.colorScheme.onBackground,
            )
        }
    }
}
```

## 主题（ThemeController）

```kotlin
@Composable
fun rememberThemeController(): ThemeController {
    return remember {
        ThemeController(
            colorSchemeMode = ColorSchemeMode.System,
            // lightColors = lightColorScheme()，darkColors = darkColorScheme() 可替换色板
            // keyColor = Color(0xFF3482FF)  动态取色时的种子色
            // colorSpec = ColorSpec.Spec2025
            // paletteStyle = PaletteStyle.TonalSpot
            // isDark 只读；由当前模式与系统深色状态推导
        )
    }
}
```

- `ColorSchemeMode`：`System`、`Light`、`Dark`、`MonetSystem`、`MonetLight`、`MonetDark`
- `ColorSpec`：`Spec2021`（当前默认）/`Spec2025`
- `PaletteStyle`：`TonalSpot`、`Neutral`、`Vibrant`、`Expressive`、`Rainbow`、`FruitSalad`、`Monochrome`、`Fidelity`、`Content`、`Cmf`
- `MiuixTheme.colorScheme`、`MiuixTheme.textStyles`、`MiuixTheme.colorSchemeMode`、`MiuixTheme.isDynamicColor`
- 可给 `MiuixTheme` 传自定义 `textStyles`（见 `colors-textstyles.md`）。
- 在主题内部动态改模式：`controller.colorSchemeMode = ...`；读取 `MiuixTheme.colorSchemeMode` 获取当前值。
- 需要读取/恢复上次选择时，在 `ThemeController(...)` 初始化时使用 `colorSchemeMode` 读取初始模式，再通过 `setColorSchemeMode()` 更新。

### 自定义色板示例

```kotlin
ThemeController(
    lightColors = customLightColors,
    darkColors = customDarkColors,
    colorSchemeMode = ColorSchemeMode.System,
)
```

### 动态取色与系统深色问题

- 动态取色依赖平台支持；`Monet*` 模式生效时 `MiuixTheme.isDynamicColor` 为 true，颜色来自系统壁纸/动态色。
- Android 上 OriginOS 可能强制跟随系统深色：在 Manifest 的 `<application>` 中加 `<meta-data android:name="android.vivo_nightmode_support" android:value="false" />` 以允许应用主题自行控制。

## 刘海/挖孔屏（Display Cutout Fix）

Miuix 的 `Scaffold` 与 `GlassTopAppBar` 已内置 `ProvideDisplayCutoutFix`：自动给标题栏横向应用 `WindowInsets.displayCutout` 并随滚动渐隐；如无需可关闭：

```kotlin
val fix = LocalDisplayCutoutFixEnabled.current
CompositionLocalProvider(LocalDisplayCutoutFixEnabled provides false) { ... }
```

个别希望完全自管的页面可添加多个 `WindowInsets.displayCutout`；系统自带挖孔模拟时，某些屏幕方向下的切口不应出现，`ProvideDisplayCutoutFix` 只会在非自身添加的情况下应用。

## Overlay/Window 组件的宿主

- 所有 `Overlay*` 组件（`OverlayListPopup`、`OverlayDialog` 等）依赖 `Scaffold` 中的 `MiuixPopupHost` 来显示内容，因此 **页面必须放在 `MiuixTheme { Scaffold { ... } }` 之中**。
- `WindowBottomSheet`/`WindowDialog` 使用平台窗口弹出，不需要 `MiuixPopupHost`；移动端优先用 `Overlay*`。
- `Scaffold` 的 `bottomBar` 示例：

```kotlin
Scaffold(
    bottomBar = { NavigationBar { /* ... */ } }
) { padding -> /* content */ }
```

## 最佳实践摘要

- 优先使用 Miuix 设计 token（`MiuixTheme.colorScheme` / `MiuixTheme.textStyles`），不要硬编码色值或文字样式。
- 组件按需引入，避免依赖未使用的玻璃/模糊模块。
- 页面结构优先：`Scaffold` + `TopAppBar` + 内容滚动容器；导航用 `NavigationBar`/`NavigationRail`。
- 表单与设置使用 `TextField`（新 `TextFieldState`）与 Preference 组件保持一致的圆角、内边距和交互反馈。
- 注意 `miuix-blur` 的平台限制，Android 33 以下自动回退不透明玻璃。
