# 03 · 排版、圆角与空间网格

> 数字不抖动、圆角有层次、网格有纪律 —— 这是「精密感」的来源。

---

## 3.1 字体栈与数字纪律

### 原生系统字体栈（零加载、跨平台一致）

```css
font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "SF Pro Display",
             "SF Pro Text", "Hiragino Sans GB", "Helvetica Neue", sans-serif;
```

- 不加载任何 Web 字体，直接用系统字体，保证零依赖与最快首屏。
- `"PingFang SC"` 排在中文字体前列，中文渲染优先。
- 全局加抗锯齿：`-webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale;`

### 紧凑大标题（`.heading-tight`）

```css
.heading-tight { letter-spacing: -0.028em; }
.hero h1 {
  font-size: clamp(28px, 4vw, 38px);
  font-weight: 700;
  letter-spacing: -0.03em;
  line-height: 1.15;
}
```

- 大字号 + 负字距是 Apple 大标题的招牌质感。
- `clamp(28px, 4vw, 38px)` 让标题在小屏自动收缩、大屏封顶，不用写一堆媒体查询。

### 强制等宽数字（`.tnum`）—— 这是硬规矩

```css
.tnum {
  font-variant-numeric: tabular-nums;
  font-feature-settings: "tnum" 1;
}
```

**所有**时间、百分比、反应时、题号、编号、步数、倒计时，一律加 `.tnum`，否则动态更新时数字宽度变化会导致界面左右抖动。

> 这是最容易漏、也最影响「精密感」的一条。检查清单：凡是会变化的数字，有没有 `.tnum`？

---

## 3.2 同心圆角（Concentric Radius）

严格遵循**外大内小**：

```
外层主卡片  24px  ── .card / .theater-card / .hero-scene-card
  └ 中层内嵌 18px  ── .bento-panel / .theater-canvas / .mbti-family-band / .option-card
      └ 内层部件 14px  ── .card-art-strip / .mbti-char-tile / .apple-input / .citation-box
         └ 胶囊按钮 9999px ── 所有 .btn / .badge / .dim-chip / .pill-stat
```

**经验值**：相邻两层圆角差 `6px`（24→18→14）最协调。若嵌套层更多，可继续 `10px`，但不要小于 10px，否则像直角。

---

## 3.3 布局容器与响应式断点

| 容器 | 宽度 | 说明 |
| :--- | :--- | :--- |
| 大厅容器 `.container` | `max-width: 1120px` | 首页 Bento 矩阵 |
| 专注舞台卡 `.stage-card` | `max-width: 660px` | 常规作答态 |
| 舞台宽版 `.stage-card-wide` | `max-width: 860px` | 图鉴入口态 |
| 报告容器 `.report-wrap` | `max-width: 940px` | 垂直 Stack，`gap: 18px` |

### Bento 网格（首页实验卡）

```css
.bento-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
}
@media (max-width: 960px) { .bento-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
@media (max-width: 640px) { .bento-grid { grid-template-columns: 1fr; } }
```

- `3 列 (>960px)` → `2 列 (641–960px)` → `1 列 (≤640px)`。
- 网格统一 `gap: 18px`，这是全站的「呼吸间距」。

### 报告页网格族

| 类 | 列数 | 断点 |
| :--- | :--- | :--- |
| `.bento-2col` | 2 | `≤720px` → 1 |
| `.bento-3col` | 3 | `≤820px` → 1 |
| `.func-grid-4` | 4 | `≤860px` → 2；`≤520px` → 1 |
| `.kpi-grid` | 4 | `≤760px` → 2 |
| `.insight-grid` | 2 | `≤720px` → 1 |
| `.trait-grid-5` | 5 | `≤820px` → 2 |

---

## 3.4 关键移动端陷阱（务必记牢）

```css
html, body {
  overflow-x: clip;   /* 不是 hidden！ */
}
```

**为什么是 `clip` 不是 `hidden`**：
- `overflow-x: hidden` 会隐式创建一个滚动容器，导致子元素 `position: sticky`（吸顶毛玻璃预览栏）失效。
- `overflow-x: clip` 只是裁掉水平溢出，**不创建滚动容器**，`sticky` 正常工作。

> 这是本系统里最隐蔽、踩了最难查的坑。凡是「吸顶栏在移动端不吸」的 bug，九成是这个原因。

---

## 3.5 间距节奏

- **页面留白**：`.container { padding: 32px 20px 60px }`（顶部 32、左右 20、底部 60，底部多留避免内容贴边）。
- **模块间距**：卡片之间 `18px`，报告 Stack 之间 `18px`，模块内部 `14px`。
- **卡片内边距**：主卡 `20–24px`，内嵌面板 `18–22px`，小部件 `14–16px`。
- **文字行高**：正文 `1.5–1.68`，大标题 `1.15`。

> 大原则：**间距用 18/14 为主、24 为顶，避免出现 13、17 这类零碎值**，保持节奏干净。
