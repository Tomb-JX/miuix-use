# 颜色方案与文字样式

## 颜色方案 ColorScheme

`MiuixTheme.colorScheme` 的类型是 `Colors`。文档中的默认色板按「浅色 / 深色」列出（非动态取色；动态取色 Monet 模式会按种子色生成整套）。

| Token | 浅色 | 深色 | 用途要点 |
| --- | --- | --- | --- |
| `primary` | `#3482FF` | `#277AF7` | 主强调色、选中、链接、主按钮 |
| `onPrimary` | `#FFFFFF` | `#FFFFFF` | 主色上的内容 |
| `primaryVariant` | `#3482FF` | `#0073DD` | 主色变体 |
| `disabledPrimary` | `#A6CCFF` | `#183863` | 不可用主色 |
| `disabledOnPrimary` | `#FFFFFF` | `#8AB2EC` | 不可用主色上的内容 |
| `disabledPrimaryButton` | `#C2D9FF` | `#232D3F` | 主按钮禁用背景 |
| `disabledOnPrimaryButton` | `#FFFFFF` | `#67768F` | 主按钮禁用文字 |
| `disabledPrimarySlider` | `#C2D9FF` | `#232D3F` | 主滑块禁用 |
| `disabledOnPrimarySlider` | `#FFFFFF` | `#67768F` | 主滑块禁用内容 |
| `error` | `#E94634` | `#F12522` | 错误、危险操作（删除等） |
| `disabledErrorButton` | `#FFD6D2` | `#4F1511` | 错误按钮禁用 |
| `disabledOnErrorButton` | `#FFFFFF` | `#B37771` | 错误按钮禁用文字 |
| `secondary` | `#E6E6E6` | `#505050` | 次要按钮、普通控件 |
| `onSecondary` | `#000000` | `#FFFFFF` | 次要色上的内容 |
| `secondaryVariant` | `#F0F0F0` | `#434343` | 次要按钮、默认输入框、普通按钮（`ButtonDefaults.buttonColors` 默认值） |
| `onSecondaryVariant` | `#303030` | `#D9D9D9` | 次要色上的内容 |
| `disabledSecondaryVariant` | `#F2F2F2` | `#3A3A3A` | 禁用次要按钮 |
| `disabledOnSecondaryVariant` | `#B3B3B3` | `#5E5E5E` | 禁用次要按钮文字 |
| `secondaryContainer` | `#F0F0F0` | `#434343` | 次级容器 |
| `onSecondaryContainer` | `#A9A9A9` | `#7C7C7C` | 次级容器上的内容 |
| `secondaryContainerVariant` | `#F0F0F0` | `#4F4F4F` | 次级容器变体 |
| `onSecondaryContainerVariant` | `#C2C2C2` | `#646464` | 次级容器变体上的内容 |
| `tertiaryContainer` | `#EAF2FF` | `#2B3B54` | 第三色容器（浅蓝背景） |
| `onTertiaryContainer` | `#3482FF` | `#4788FF` | 第三色容器上的内容 |
| `background` | `#FFFFFF` | `#242424` | 页面背景 |
| `onBackground` | `#000000` | `#E6FFFFFF` | 页面背景上的文本（也用于默认文字颜色） |
| `onBackgroundVariant` | `#8C93B0` | `#787E96` | 次要文字、说明 |
| `surface` | `#F7F7F7` | `#000000` | 页面表面/底色 |
| `onSurface` | `#000000` | `#F2F2F2` | 表面文本 |
| `disabledOnSurface` | `#B3B3B3` | `#5E5E5E` | 禁用表面文本 |
| `surfaceVariant` | `#FFFFFF` | `#242424` | 表面变体 |
| `surfaceContainer` | `#FFFFFF` | `#242424` | **白卡片/普通容器**（深色为深灰） |
| `onSurfaceContainer` | `#000000` | `#E6FFFFFF` | 卡片文本 |
| `disabledOnSurfaceContainer` | `#B3B3B3` | `#5E5E5E` | 卡片禁用文字 |
| `onSurfaceContainerVariant` | `#959595` | `#737373` | 卡片次要文字 |
| `surfaceContainerHigh` | `#F0F0F0` | `#292929` | 高层容器 |
| `surfaceContainerHighest` | `#E8E8E8` | `#2D2D2D` | 最高层容器 |
| `outline` | `#D9D9D9` | `#404040` | 描边 |
| `dividerLine` | `#E0E0E0` | `#393939` | 分割线 |
| `windowDimming` | `#4D000000` | `#99000000` | 弹窗遮罩 |

使用规则：

- 页面底色用 `surface`/`background`，卡片/表单容器用 `surfaceContainer`（或 `surfaceVariant`）。
- 文本层级：主文本 `onSurface`/`onBackground`，卡片主文本 `onSurfaceContainer`，次要文本 `onSurfaceContainerVariant`/`onBackgroundVariant`。
- 危险操作（删除等）：`error` + `onError`；禁用态用对应 `disabled*` token。
- 不要把 Material3 的 `MaterialTheme.colorScheme` 混进来；Miuix 自己维护 `MiuixTheme.colorScheme`。
- 动态取色下 `MiuixTheme.isDynamicColor` 为 true，此时某些 token（如强调按钮/选中）会取动态色；需要区分可用它判断。

## 文字样式 TextStyles

`MiuixTheme.textStyles` 内置 14 个样式（字号，默认字重/行高以源码为准）：

| 样式名 | 字号 | 用途 |
| --- | --- | --- |
| `main` | 17sp | 正文默认 |
| `paragraph` | 17sp，lineHeight 1.2em | 长文段落 |
| `body1` | 16sp | 正文/内容 |
| `body2` | 14sp | 辅助正文 |
| `button` | 17sp | 按钮文字 |
| `footnote1` | 13sp | 小注释、辅助信息 |
| `footnote2` | 11sp | 最小注释 |
| `headline1` | 17sp | 与 main 接近的标题 |
| `headline2` | 16sp | 小标题 |
| `subtitle` | 14sp，Bold | 分组副标题/强调 |
| `title1` | 32sp | 大标题 |
| `title2` | 24sp | 二级标题 |
| `title3` | 20sp | 三级标题 |
| `title4` | 18sp | 四级标题 |

- 默认情况下文字颜色由 `onBackground` 自动作为默认文字颜色（在主题组合内按需传入）。
- 自定义字体（例如整个应用使用自定义字族）时，先调用 `defaultTextStyles()` 取当前默认样式，再逐项 `.copy(fontFamily = ...)`，传给 `MiuixTheme(textStyles = ...)`；不要硬编码 `fontSize`/`fontWeight`，保留 `TextStyle` 的名称来源。

```kotlin
val base = defaultTextStyles()
val styles = base.copy(
    main = base.main.copy(fontFamily = myFont),
    paragraph = base.paragraph.copy(fontFamily = myFont),
    button = base.button.copy(fontFamily = myFont),
    // 其他常用项同理
)
MiuixTheme(controller = controller, textStyles = styles) { ... }
```

- 组件内部文字默认走各自 `*Defaults`（如 `ButtonDefaults.TextStyle = MiuixTheme.textStyles.button`、`TextDefaults.TextStyle = MiuixTheme.textStyles.body2`、`SmallTitleDefaults.SmallTitleTextStyle = MiuixTheme.textStyles.title4` 等）。
- 不要混用 `androidx.compose.material3.Typography`。
