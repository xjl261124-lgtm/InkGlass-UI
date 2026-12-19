# 08 · 响应式与移动端规范

> 移动端一等公民。断点、触控尺寸、以及那个「不吸顶」的经典坑。

---

## 8.1 全局断点速查

| 断点 | 发生什么 |
| :--- | :--- |
| `960px` | Bento 网格 `3 → 2` 列 |
| `860px` | `.func-grid-4` `4 → 2` 列 |
| `820px` | `.hero`、`.showcase-card` 变单列；`.bento-3col` `3 → 1`；`.trait-grid-5` `5 → 2` |
| `760px` | `.kpi-grid` `4 → 2`；`.mbti-char-grid.cols-5` `5 → 3` |
| `720px` | `.theater-grid`、`.insight-grid`、`.bento-2col` 变单列 |
| `640px` | Bento 网格 `2 → 1`；`.mbti-char-grid` `4 → 2` |
| `600px` | `.stage-card` 内边距收紧 |
| `560px` | 吸顶预览栏折叠为纵向 |
| `520px` | `.stroop-grid` `4 → 2`；`.func-grid-4` `2 → 1` |
| `480px` | 隐藏品牌副标题 |

**记忆法**：内容越「信息密集」越晚坍缩（报告 4 格 KPI 到 760 才缩），越「图文块」越早坍缩（Bento 卡 960 就缩）。

---

## 8.2 移动端触控尺寸

| 组件 | 高度/尺寸 | 说明 |
| :--- | :--- | :--- |
| 主按钮 `.btn` | padding `11px 22px`（约 44px 高） | 达苹果 44pt 触控标准 |
| 数字键 `.ios-key` | `52px` | 好按不误触 |
| 数字槽 `.digit-slot` | `42×52px` | 展示用，无需点击 |
| 选项 `.option-card` | padding `14px 16px` | 整块可点 |
| 量表 `.likert-btn` | padding `14px 18px` | 整行可点 |

**原则**：**可点击区域尽量整块可点**（卡片、整行），而不是只给一个小圆点/小字加点击。

---

## 8.3 移动端三大坑

### 坑 1：`overflow-x: hidden` 会让 sticky 失效

```css
html, body { overflow-x: clip; }   /* ✅ 正确 */
/* html, body { overflow-x: hidden; }  ❌ 会让吸顶预览栏 sticky 失效 */
```

原因：`hidden` 创建滚动容器，`sticky` 相对该容器定位失效；`clip` 只裁剪、不建容器。

### 坑 2：`viewport-fit=cover` 处理刘海屏

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
```

配合安全区 padding（如 `env(safe-area-inset-bottom)`）可避免内容顶到 Home 指示条。

### 坑 3：`-webkit-tap-highlight-color: transparent` 消除点击闪蓝

```css
* { -webkit-tap-highlight-color: transparent; }
```

不消的话，移动端点按钮会闪一个蓝色高亮块，很破坏质感。

---

## 8.4 吸顶预览栏的完整写法

```css
.mbti-char-preview-bar {
  position: sticky;
  top: 62px;              /* 顶栏高 58px + 4px 缓冲 */
  z-index: 25;            /* 低于顶栏 z-40，高于内容 */
  padding: 12px 16px;
  border-radius: var(--radius-md);
  background: var(--bg-tooltip);
  backdrop-filter: saturate(180%) blur(18px);
  border: 1px solid var(--border-strong);
  box-shadow: var(--shadow-card);
}
@media (max-width: 560px) {
  .mbti-char-preview-bar { top: 60px; flex-direction: column; align-items: flex-start; }
}
```

**要点**：
- `top` 必须等于「顶栏高度 + 缓冲」，否则会钻到顶栏底下。
- 移动端改纵向堆叠（`flex-direction: column`），避免内容挤。
- 毛玻璃 + 高不透明底（`0.92/0.94`）保证吸顶时下滚内容透过来也清晰可读。

---

## 8.5 响应式测试清单

上线前对照自检：

- [ ] 375px 宽（iPhone 13 mini）下 Bento 是否单列、无横向滚动
- [ ] 吸顶预览栏在 iOS Safari 下是否正常吸顶（用真机测，模拟器可能不触发 bug）
- [ ] 深色 + 浅色各测一遍
- [ ] 数字倒计时/步数是否加了 `.tnum`（有无抖动）
- [ ] 系统开启「减弱动态效果」后动画是否停止（`prefers-reduced-motion`）
