# 玻璃动效与转场（GlassMotion）

Miuix 的一镜到底/展开收起动画由 `miuix-glass` 的玻璃变换体系驱动，官方说明见文档「Glass」与仓库 `.github`/分析文档 `标签页卡片放大动画分析.md`。

## 设计模型

一次转场由四组随进度变化的量组成：

1. **几何（bounds）**：内容面板的矩形位置/大小，从锚点（被点击元素）到目标全屏/目标元素。
2. **中心（center）**：几何中心，用于保证缩放围绕正确的中心点而不是默认中点。
3. **内容材质（contentMaterial）**：内容层的透明度/混合比例（由延迟启动的 tween 近似实现）。
4. **图标材质（iconMaterial）**：锚点图标/按钮的透明度与缩放（先于内容淡出）。

Miuix 的 `GlassMotion` 提供四条曲线（`transformBounds`、`transformCenter`、`transformContentMaterial`、`transformIconMaterial`），每个都是 `GlassMotionSpec`（`spring` 或 `tween` + `visibilityThreshold`），默认使用与 HyperOS 一致的 spring 参数。**一镜到底动画必须按这四条曲线来做，而不是只做 `scale + alpha`。**

参考实现（`miuix-glass/.../glass/internal/GlassMotion.kt`）：

```kotlin
val progress = updateTransition(targetState = isOpen, label = "glass")

val bounds by progress.animateFloat(
    transitionSpec = { GlassMotion.transformBounds(targetState) },
    label = "bounds",
) { if (it) 1f else 0f }

// 同一转场里还有 center / contentMaterial / iconMaterial 三条
```

## 几何插值：圆角矩形

锚点矩形到目标矩形逐帧插值，**四角半径分别插值**（从锚点形状半径到目标形状半径），不要只改大小或二次圆角：

```kotlin
// 进度 p：0=锚点，1=目标
val rect = lerp(anchorRect, targetRect, p)          // 左/上/宽/高
val radius = lerp(anchorRadius, targetRadius, p)    // 或分别 topStart/topEnd/...
Modifier.graphicsLayer {
    translationX = ...; translationY = ...
    scaleX = ...; scaleY = ...
    clip = true
    shape = RoundedCornerShape(radius)
    transformOrigin = TransformOrigin(0.5f, 0.5f)
}
```

要点：

- 锚点矩形通过 `onGloballyPositioned { it.boundsInRoot() }` 获取，并与目标布局在同一坐标系内计算。
- 使用 `Layout`/自定义 `Modifier` 只做变换，不要每帧用新的约束去重新测量内容（否则图标、文本重排会产生抖动）。
- 内容层在测量阶段按目标尺寸测量一次，动画只通过 `graphicsLayer` 做平移/缩放/裁剪/透明度。
- 锚点元素的初始旋转/圆角变化也参与插值（例如圆形按钮 → 圆角面板）。
- 动画过程中保持命中区域与视觉矩形一致；结束（`p == 1`）后切换为真实全屏页面，保证滚动/输入正常工作。

## 弹簧参数（`GlassMotion` 默认）

| 阶段 | 曲线 | 参数 |
| --- | --- | --- |
| 几何 `transformBounds` | `spring` | `dampingRatio = 1.0f`、`stiffness = 146f`（`bounce = 0`） |
| 中心 `transformCenter` | `spring` | `dampingRatio = 1.0f`、`stiffness = 146f` + 延迟参数 |
| 内容 `transformContentMaterial` | `tween` | `durationMillis = 80`、`easing = EaseInOut`、延迟 50ms（按过渡方向） |
| 图标 `transformIconMaterial` | `tween` | `durationMillis = 100`、`easing = EaseOut`（先于内容淡出） |

- 过冲（bounce > 0）会让插值超出 `[0,1]`，进而产生**负圆角半径**或超出屏幕的缩放，务必对结果 `coerceIn`/`coerceAtLeast(0f)`（Miuix 内部已处理，但自写插值时需自己处理）。
- `transformBounds` 的 `target` 语义决定展开/收起曲线，使用 `GlassMotion.transformBounds(targetState)` 保持与库一致。

## 页面转场（单 Activity 内）

Miuix 没有强制单一导航方案。基于 Miuix 的页面级一镜到底建议：

1. 维护页面栈，每个页面记录 `screen`、`anchorRect`（来自触发元素的 `boundsInRoot()`）、`anchorRadius` 与快照/不需要快照。
2. 转场中用 `updateTransition` 驱动四条 `GlassMotion` 曲线；几何在 `Layout` 中应用到面板/内容层；`contentMaterial`/`iconMaterial` 用于内容层和锚点图标的 alpha。
3. 转场期间把面板背景设为不透明（玻璃可用 `glassSurface`/`GlassPopupDefaults` 的材质），内容层按 `p` 的进度绘制；`p >= 0.99` 后显示真实页面。
4. 收起时反向：目标变回锚点矩形、锚点图标延迟显示；页面内容先淡出（`contentMaterial` 反向）。
5. 只把该动画用于被点击的元素到页面；导航栏切页等非锚点场景使用淡入淡出/共享轴（fade + slide/tab 切换淡入即可）。

### 与玻璃的关系

- 若面板需要玻璃效果：用 `glassSurface(backdrop, ...)` 或 `glassPanel(backdrop, ...)` 做背景，几何变换作用于**包含内容的面板容器**；尽量让模糊采样区域与内容层一致，避免大面积全屏 `RenderEffect` 逐帧重算导致掉帧。
- 页面内容（滚动列表等）不要整屏套 `graphicsLayer` 缩放做展开；改变状态后切换为正常布局，避免持续缩放引起文本重排/锯齿。

## GlassTransformPopup 弹层动画

`GlassTransformPopup`（在 `miuix-glass` 内）把锚点弹层做成与页面一致的一镜到底：

- 由锚点 `Rect`（窗口坐标）展开到目标弹层区域，再收起回锚点。
- 内容在 `GlassTransformPopup` 的 content 槽位渲染，面板使用玻璃材质（`GlassPopupDefaults` 的圆角/阴影/描边）。
- 使用 `GlassMotion.transformBounds/Center/ContentMaterial/IconMaterial` 四曲线；动画结束后才真正交互（或保持可点击，按组件实现）。
- 扩展方式：若默认参数不够，可通过 `GlassTransformPopupDefaults` 的 `TransitionSpec` 参数调整时序/弹簧，但不要绕开四曲线模型自写一套 `AnimatedContent`。

## 卡片展开（标签页卡片放大动画）

仓库中的 `标签页卡片放大动画分析.md` 总结了 Miuix 卡片展开的关键点，可复用的核心结论：

- 用 `Animatable<Float>` 驱动单一进度，`animateTo(1f, spring(dampingRatio = 1f, stiffness = 146f))`（与 `GlassMotion` 弹簧一致），不要同时跑多个互不协调的动画。
- 进度映射为矩形 + 四角圆角半径的 5 个插值（`lerp(start, end, t)`），四角独立插值。
- 起点卡片、终点卡片（详情页）的布局矩形必须来自同一坐标系（通常为根容器坐标）；终点被点击卡片在展开前不可见，用快照（`rememberGraphicsLayer`+`drawWithContent`+`toImageBitmap` 或 `rememberGraphicsLayer` 记录后 `Image` 绘制）作为展开中的内容。
- 展开过程：卡片快照放大到详情卡片位置；进度到 1 后真实详情页可见并替换快照。
- 收起过程：详情页可见 → 进度 1→0，快照从终点缩回起点；期间对起点卡片做透明度/可见性控制，最后恢复。
- 只动画内容层，不在动画过程中切换布局测量；避免每帧重排。

```kotlin
val progress = remember { Animatable(0f) }
// 展开 on click
LaunchedEffect(Unit) {
    progress.animateTo(1f, spring(dampingRatio = 1f, stiffness = 146f))
}
val t = progress.value
val r = lerp(anchorRect, targetRect, t)
```

## 性能与正确性清单

- [ ] 曲线来自 `GlassMotion`，不是随手 `tween(300, FastOutSlowIn)`
- [ ] 锚点 rect 用 `boundsInRoot()` / popup 用 `boundsInWindow()`，坐标系一致
- [ ] 几何插值对所有半径做 `coerceAtLeast(0f)`
- [ ] 内容只在目标布局下测量一次，动画使用 `graphicsLayer` 变换
- [ ] `p >= 0.99` 切换真实页面，结束状态无残留 clip/alpha/translation
- [ ] 转场中禁用重复点击（或排队），返回键能中断并反向收起
- [ ] 弹层/popup 的动画遵循 `GlassTransformPopup` 的四曲线，不用 `if (show)` 包住弹层
