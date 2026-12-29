# miuix-use

Agent Skill：在 Compose / Compose Multiplatform 项目中使用 [Miuix](https://github.com/compose-miuix-ui/miuix) 组件库的实用指南。

内容只覆盖 Miuix 组件库自身：模块与依赖、主题/颜色/文字样式、Symbol 图标、基础/扩展/Glass 组件、弹层宿主、玻璃材质与采样、GlassMotion 动效、常见 Miuix 组件坑位。

## 使用方式

1. 将本仓库放入 Agent 的 skills 目录（目录名 `miuix-use`）：
   - DeepSeek Harness：`~/.dsh/skills/miuix-use/`
   - Claude Code：`~/.claude/skills/miuix-use/`
   - 项目级：`<repo>/.claude/skills/miuix-use/`（按所用 Agent 的规范）
2. 在涉及 Miuix 的会话中，Agent 会根据 `SKILL.md` 的 `description` 自动加载，并按其中的路由读取 `references/`。

```text
miuix-use/
├── SKILL.md
├── README.md
├── LICENSE
└── references/
    ├── getting-started.md
    ├── colors-textstyles.md
    ├── icons.md
    ├── components-basic.md
    ├── components-preference.md
    ├── components-glass.md
    ├── motion.md
    └── troubleshooting.md
```

## 内容来源

- Miuix 官方文档站：<https://compose-miuix-ui.github.io/miuix/zh_CN/>
  - Getting Started、Theme、Colors、Text Styles、Icons、Glass、Components（Basic / Extended / Glass）
- Miuix 仓库源码与文档（`docs/`、`miuix-*/`、`标签页卡片放大动画分析.md`）。

Miuix 仍属实验性组件库，API 可能随版本变化；使用时请以项目实际依赖版本（示例坐标基于 `0.9.5-rc06`）的源码与文档为准。

## License

Apache-2.0（见 `LICENSE`）。Miuix 组件库本身同样使用 Apache-2.0。
