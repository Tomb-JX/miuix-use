# miuix-use

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/agent--skill-SKILL.md-6f42c1.svg)](SKILL.md)
[![Miuix](https://img.shields.io/badge/Miuix-0.9.5--rc06-3482ff.svg)](https://github.com/compose-miuix-ui/miuix)
[![Kotlin](https://img.shields.io/badge/Kotlin-Compose%20Multiplatform-7f52ff.svg)](https://www.jetbrains.com/kotlin/)

> **Agent Skill for [Miuix](https://compose-miuix-ui.github.io/miuix/zh_CN/)** — a Compose Multiplatform UI component library with HyperOS-inspired design.

`miuix-use` 让 AI 编程 Agent 在 Compose / Compose Multiplatform 项目中**正确地使用 Miuix 组件库**：从依赖接入、主题配置、组件选型到玻璃材质与动效，都按 Miuix 官方文档与源码整理的参考是一步到位，而不是凭 Material Design 的先验去猜。

---

## ✨ 它能做什么

| 能力 | 说明 |
| :--- | :--- |
| **快速接入** | 模块划分、KMP / Android 依赖坐标、`MiuixTheme` / `ThemeController` 初始化、`Scaffold` 弹层宿主要求 |
| **主题系统** | 完整 `ColorScheme` token 表（浅/深色）、14 种 `TextStyles`、动态取色（Monet）与自定义字族 |
| **图标** | `MiuixIcons.Symbol` 可变图标、`SymbolWeights` 字重、`Symbol` / `toImageVector` / `rememberSymbolPainter` 三种用法 |
| **组件选型** | 基础 37 个、扩展 16 个、Glass 17 个组件全索引与常用 API 示例 |
| **玻璃设计** | `layerBackdrop` 采样规则、`glassPanel` / `Modifier.glass` 材质 API、所有 Glass 组件默认值与用法 |
| **动效** | `GlassMotion` 四条曲线（bounds / center / contentMaterial / iconMaterial）、圆角矩形一镜到底、卡片展开、`GlassTransformPopup` |
| **避坑指南** | 弹层不显示、玻璃发灰、`progressiveBlur`、`TextField` 占位符、图标风格不一致等 Miuix 特有问题的原因与修复 |

所有内容**只覆盖 Miuix 组件库自身**（官方文档 + 仓库源码），不混入其他 UI 库或私有项目经验。

---

## 📦 安装

把本仓库放到所用 Agent 的 skills 目录，并确保目录名是 `miuix-use`：

```bash
# DeepSeek Harness（用户级）
git clone https://github.com/<your-name>/miuix-use.git ~/.dsh/skills/miuix-use

# Claude Code（用户级）
git clone https://github.com/<your-name>/miuix-use.git ~/.claude/skills/miuix-use

# 或作为项目级 skill（按所用 Agent 的规范）
git clone https://github.com/<your-name>/miuix-use.git <repo>/.claude/skills/miuix-use
```

也可以直接下载 ZIP 解压，把 `miuix-use/` 放进任意 skills 目录。重启 Agent 或新建会话后生效。

---

## 🚀 使用

当你在会话中提到 Miuix、`MiuixTheme`、Miuix 组件、玻璃 UI 等任务时，Agent 会自动加载 `SKILL.md` 并按需读取 `references/`。

示例触发：

```text
用 Miuix 把当前 Compose 设置页改成分组卡片风格，顶部加 GlassTopAppBar
Miuix 的玻璃背景为什么是灰的？
帮我把这个页面迁移到 MiuixTheme + GlassNavigationBar
用 Miuix 做一个一镜到底的详情页展开动画
```

最小接入示例：

```kotlin
val controller = remember { ThemeController(ColorSchemeMode.System) }

MiuixTheme(controller = controller) {
    Scaffold {
        Text(
            text = "Hello Miuix",
            style = MiuixTheme.textStyles.main,
            color = MiuixTheme.colorScheme.onBackground,
        )
    }
}
```

---

## 📖 文档结构

```text
miuix-use/
├── SKILL.md                          # 主入口：适用范围、接入流程、核心规则、路由表、自检清单
├── README.md                         # 本说明
├── LICENSE                           # Apache-2.0
└── references/
    ├── getting-started.md            # 模块/依赖、ThemeController、Scaffold 与弹层宿主、挖孔屏修复
    ├── colors-textstyles.md          # ColorScheme token 表、TextStyles 表、自定义主题与字族
    ├── icons.md                      # Symbol 图标、字重、三种使用方式
    ├── components-basic.md           # 基础组件清单与常用 API 示例
    ├── components-preference.md      # 扩展组件与设置页组合
    ├── components-glass.md           # backdrop 采样、材质 API、Glass 组件全集
    ├── motion.md                     # GlassMotion 四条曲线、几何插值、卡片放大、GlassTransformPopup
    └── troubleshooting.md            # Miuix 组件常见问题速查
```

按任务读取，避免一次性加载全部内容：

| 你想做什么 | 读哪个文件 |
| :--- | :--- |
| 加依赖、跑起第一个 Miuix 页面 | `getting-started.md` |
| 定制颜色/字体/深色模式 | `colors-textstyles.md` |
| 替换或添加图标 | `icons.md` |
| 使用 Button/TextField/Card/TopAppBar/弹层 | `components-basic.md` |
| 做设置页、偏好行、下拉选择 | `components-preference.md` |
| 做玻璃栏、玻璃面板、玻璃弹窗 | `components-glass.md` |
| 做一镜到底/卡片展开动效 | `motion.md` |
| 排查组件问题 | `troubleshooting.md` |

---

## 🔧 适用范围与版本

- **适用**：使用 Miuix（`top.yukonga.miuix.kmp`）的 Compose / Compose Multiplatform 项目（Android、Desktop、iOS/macOS、Web）。
- **版本基准**：Miuix `0.9.5-rc06`、Kotlin `2.5.0`、Compose Multiplatform `1.13.0`、Android `minSdk 33` / `targetSdk 37`。
- Miuix 仍在快速迭代，API 可能变化；**遇到差异时以项目实际依赖版本的源码和官方文档为准**。

参考资料：

- Miuix 文档站（中文）：<https://compose-miuix-ui.github.io/miuix/zh_CN/>
- Miuix 仓库：<https://github.com/compose-miuix-ui/miuix>

---

## 🤝 贡献

发现 Miuix 新版本带来的 API 差异或补充内容，欢迎提交 Issue / PR：

1. Fork 本仓库
2. 新建分支修改 `SKILL.md` 或 `references/`
3. 确保内容只涉及 Miuix 官方能力，并保持示例可编译
4. 提交 Pull Request

---

## 📄 许可证

本项目基于 [Apache License 2.0](LICENSE) 发布。Miuix 组件库本身同样使用 Apache-2.0 协议。

---

## 免责声明

本项目为第三方整理的 Agent Skill，非 Miuix 官方仓库产物。Miuix 名称与相关文档内容版权归 compose-miuix-ui 项目及贡献者所有；本仓库仅整理其公开文档与源码信息，所有示例代码归属原项目。
