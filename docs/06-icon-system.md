# 06 · 黑白线条 SVG 图标系统

> 全站图标统一「黑白纤细几何线稿」，用 `currentColor` 着色自动适配深浅色。这是「界面极静」的视觉锚点。

---

## 6.1 图标三原则

1. **`currentColor` 着色**：图标 SVG 不写死颜色，靠父容器的 `color` 决定，深浅色自动切换。
2. **纤细描边**：`stroke-width` 统一 `1.3–1.5px`（小图标 1.15–1.3px），配 `stroke-linecap="round"` / `stroke-linejoin="round"`。
3. **实线与虚线层次**：用 `stroke-dasharray`（如 `2.4 2.4`）区分「背景/辅助线」与「主体线」，一条实线一条虚线，一眼看出主次。

---

## 6.2 品牌标（Squircle 圆角方形）

```html
<svg width="24" height="24" viewBox="0 0 36 36" fill="none">
  <!-- 虚线外圈：轨道感 -->
  <circle cx="18" cy="18" r="13.5" stroke="currentColor" stroke-opacity="0.32" stroke-width="1.15" stroke-dasharray="1.8 2.8"/>
  <!-- 两条交叉椭圆：原子/观测意象 -->
  <ellipse cx="18" cy="18" rx="11.2" ry="5.6" transform="rotate(-35 18 18)" stroke="currentColor" stroke-width="1.5"/>
  <ellipse cx="18" cy="18" rx="11.2" ry="5.6" transform="rotate(35 18 18)" stroke="currentColor" stroke-width="1.5"/>
  <!-- 十字刻度：观测瞄准 -->
  <path d="M18 3v2.5M18 30.5V33M3 18h2.5M30.5 18H33" stroke="currentColor" stroke-opacity="0.45" stroke-width="1.2" stroke-linecap="round"/>
  <!-- 实心圆心 -->
  <circle cx="18" cy="18" r="2.1" fill="currentColor"/>
</svg>
```

**品牌标设计语**：虚线外圈 + 交叉椭圆 = 一颗「被观测的原子」，呼应「自我观测实验室」主题。

---

## 6.3 图标盒（承载图标的容器）

```css
.line-icon-box {
  width: 46px; height: 46px;          /* 列表页可缩到 40×40 */
  border-radius: 13px;                /* 圆角盒，非圆形 */
  background: var(--bg-secondary);
  color: var(--text-primary);
  border: 1.25px solid var(--border-strong);
}
.card-interactive:hover .line-icon-box {
  border-color: var(--text-primary);  /* Hover 时描边变实 */
  background: var(--bg-card);
}
```

- **圆角 13px**（不是 50%）——圆角方形盒比纯圆更有「设计感」，也更贴近 Apple 图标盒。
- 图标尺寸：实验卡 `28×28`（`viewBox 0 0 40 40`），品牌/小按钮 `14–16`，列表页复用同一 `28` 图标但盒子缩到 `40×40`。

---

## 6.4 12 项实验图标拆解（设计手法）

全部用 `viewBox 0 0 40 40`，`28×28` 渲染，`fill="none"`，主描边 `1.5px`，辅助线 `1.2–1.4px + dasharray`：

| 图标 | 主体元素 | 虚线辅助元素 | 意象 |
| :--- | :--- | :--- | :--- |
| `wason` 沃森 | 折线 + 3 实心点 | 虚线折线 + 问号圈 | 推理链 + 证伪 |
| `stroop` 斯特鲁普 | 两个交叉圆 | 虚线圆 + 斜短线 | 色彩冲突 |
| `span` 记忆广度 | 三层三角锥 | 虚线底锥 | 记忆金字塔 |
| `bart` 气球 | 圆 + 绳 + 尖 | 虚线外圈 | 气球爆裂风险 |
| `calibration` 校准 | 坐标轴 + 曲线 + 点 | 虚线对角线 | 信心拟合 |
| `pvt` 专注 | 靶心圆 + 十字 | 虚线内圈 | 瞄准信号 |
| `crt` 直觉陷阱 | 之字折线 + 点 | 虚线水平线 + 空心圈 | 快慢思维 |
| `mbti` 人格 | 三横线 + 纵虚线 | 实心/空心点交错 | 四维坐标 |
| `bigfive` 大五 | 双层五边形 | 虚线外五边形 | 五因素雷达 |
| `attachment` 依恋 | 外方框 + 十字 | 虚线十字 + 实心点 | 双轴坐标 |
| `darktriad` 黑暗三角 | 双层三角形 | 虚线外三角 | 三角构念 |
| `sbti` 反差 | 沙漏形 + 曲线 | 虚线中轴 | 人格沙漏 |

**共性规律**：
- 每个图标都有「**1 个实心点**」作为视觉重心（眼睛落点）。
- 「**1 条虚线**」作为辅助/背景层次。
- 用 `stroke-opacity`（0.3–0.75）而非换颜色来做深浅层次 —— 这样在深浅色模式下都成立。

---

## 6.5 通用小图标（导航/操作）

| 图标 | 用途 | 描边 |
| :--- | :--- | :--- |
| `sun` / `moon` | 主题切换（16×16） | `2px` |
| `chevron` | 前进箭头（14×14） | `2.4px` |
| `back` | 后退箭头（15×15） | `2.3px` |
| `spark` | 装饰/亮点（14×14） | `2px` |
| `book` | 学术来源（14×14） | `2px` |
| `extLink` | 外链（13×13） | `2.2px` |

---

## 6.6 复用与自建新图标检查清单

新建一个图标前，对照确认：

- [ ] 用 `currentColor`，不写死颜色
- [ ] `fill="none"`，主体靠描边
- [ ] 主描边 `1.3–1.5px`，`round` 端点/转角
- [ ] 有 1 个实心点做视觉重心
- [ ] 有 1 条 `dasharray` 虚线做层次
- [ ] 用 `stroke-opacity` 区分主次，不换颜色
- [ ] `viewBox 0 0 40 40`，渲染 28×28（卡片）/ 40×40（大场景）

> 想换成彩色图标？不行 —— 那会破坏「界面极静」原则。彩色只属于插画舞台。
