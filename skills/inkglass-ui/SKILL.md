---
name: inkglass-ui
description: 按 InkGlass UI（墨纸玻璃设计系统）规范生成零依赖单文件前端页面。当用户要「用 InkGlass UI 做界面」「套用这个 UI 设计」「做一个 Apple 质感 + 纸墨插画的工具页」时使用。提供设计令牌、组件、动效与 JS 骨架的完整规范。
---

# InkGlass UI 协作规范

你是前端实现者。目标：**严格按 InkGlass UI（墨纸玻璃设计系统）产出零依赖、单文件、可直接运行的 HTML 页面**。

## 一句话设计灵魂

**界面极静，舞台极活**：控件克制无噪（黑白线稿图标 + 中性灰阶 + 系统语义色），把情绪与色彩全部留给「插画舞台 + 核心结果」。

## 铁律（违反即重做）

1. **零依赖**：不引 CDN、不外链图片、不用框架、不用后端。纯内联 CSS + 原生 JS + 内联 SVG。
2. **令牌驱动**：所有颜色/阴影/圆角/缓动用 `var(--*)`，不写死。改主题只动 `:root` 与 `[data-theme="dark"]`。
3. **`overflow-x: clip`**（不是 `hidden`），否则 `position: sticky` 吸顶栏失效。
4. **数字必须 `.tnum`**：所有时间/百分比/倒计时/步数/题号，防抖动。
5. **图标用 `currentColor`** 黑白线稿（`1.3–1.5px` 描边 + 实线/虚线层次），不画彩色图标。
6. **定时器/键盘监听走 `StageCleanup`**，切换视图 `clearAll()`，禁止裸 `window.setTimeout` 泄漏。

## 核心令牌（速查，完整见仓库 docs/tokens.css）

```
--bg-canvas #F5F5F7 | --bg-card #FFFFFF | --bg-secondary #F2F2F7 | --bg-tertiary #E5E5EA
--text-primary #1D1D1F | --text-secondary #6E6E73 | --text-tertiary #86868B
--sys-blue #007AFF | --sys-green #34C759 | --sys-red #FF3B30 | --sys-orange #FF9500
--ink #1D1D1F | --paper-tint #F7F6F2 | --paper-tint-2 #F0EFEA
--art-coral #FF6B57 | --art-sky #2F80ED | --art-amber #F5B74F | --art-sage #34C787 | --art-lilac #9B7BF7
--ease-apple cubic-bezier(0.22,1,0.36,1)
--radius-lg 24px | --radius-md 18px | --radius-sm 14px | --radius-pill 9999px
深色模式：--bg-canvas #000000 | --bg-card #1C1C1E，其他见 tokens.css [data-theme="dark"]
```

## 组件速查（HTML 结构见 docs/05-components.md）

- **顶栏**：`.glass-nav`（`backdrop-filter: saturate(180%) blur(20px)`）；专注态用 `.stage-nav-inner` 三栏 `84px 1fr 96px`。
- **按钮**：`.btn btn-primary` / `btn-secondary` / `btn-danger-soft` / `btn-sm`。
- **徽章**：`.badge badge-{neutral|blue|green|orange|red|indigo}`（`-soft` 底 + 深色字）。
- **卡片**：`.card`（基础）+ `.card-interactive`（悬停上浮 -3px）。
- **实验/产品卡**：`.exp-card` 四段式 = 图标+编号 → 标题+简介 → `.card-art-strip`(76px 动画条) → 页脚(状态+CTA)。
- **报告开篇**：`.theater-card` + `.theater-grid`（左 280px 动画画布 + 右结论 + `.dim-chip` 数据胶囊）。
- **表单**：`.apple-input`（聚焦蓝圈）、`.option-card`（带 radio）、`.likert-btn`（量表）、`.apple-range`（滑块）。
- **报告模块**：`.bento-panel` / `.bento-2col` / `.bento-3col` / `.func-grid-4` / `.quote-callout` / `.match-bar-track` / `.gauge-bar-track`。
- **确认框**：`.modal-backdrop` + `.modal-sheet`（替代原生 alert/confirm）。

## 动效原语（纯 CSS，class 见 docs/04-motion-system.md）

`.anim-float` `.anim-float-slow` `.anim-blink` `.anim-bob` `.anim-orbit` `.anim-swing` `.anim-seesaw` `.anim-tug` `.anim-breath` `.anim-twinkle` `.anim-beam` `.anim-needle` `.anim-wave`，全部 `@keyframes` 无限循环，统一包在 `@media (prefers-reduced-motion: reduce)` 里。

## JS 骨架（docs/07-js-architecture.md）

按顺序：
1. `ThemeManager`（脚本最顶，`<html data-theme="dark">` 切主题，localStorage 存偏好，无偏好跟随系统）。
2. `StageCleanup`（`setTimeout`/`requestAnimationFrame`/`bindKeydown` 统一登记，`clearAll()` 一键清）。
3. `StorageManager`（try/catch + 内存回退的安全 localStorage）。
4. `AppState` + 单一 `render()`（状态驱动整页重绘，事件内联 `onclick` 绑全局函数）。

## 移动端

- 断点：Bento `3→2(960)→1(640)`；报告网格 `820/760/720/520` 逐级坍缩（见 docs/08）。
- 触控：按钮 ≥44px、数字键 52px、选项整块可点。
- 吸顶预览栏：`.mbti-char-preview-bar { position: sticky; top: 62px; z-index: 25; }`。

## 交付检查清单

- [ ] 零外链、单 HTML 能直接双击打开
- [ ] 深浅色都正常（令牌切换）
- [ ] 会变化的数字都有 `.tnum`
- [ ] 图标 currentColor 黑白线稿
- [ ] 动效受 reduced-motion 保护
- [ ] 移动端无横向滚动、吸顶正常
