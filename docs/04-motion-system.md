# 04 · 物理动效与 SVG 微动画原语

> 动效分两层：**交互物理反馈**（给控件）与 **13 种纯 CSS 动画原语**（给插画）。全部零 JS 轮询。

---

## 4.1 交互物理曲线

### 统一缓动

```css
--ease-apple: cubic-bezier(0.22, 1, 0.36, 1);
```

特征：**快启慢收、无回弹过冲**，是苹果弹簧曲线的「省电版」。

### 三个标准交互

| 交互 | 实现 | 时长 |
| :--- | :--- | :--- |
| 页面入场 `.animate-enter` | `translateY(10px) scale(0.992) → none` + `opacity 0→1` | `0.34s` |
| 卡片悬停 `.card-interactive:hover` | 上浮 `-3px` + 阴影深化 | `0.24s` |
| 卡片按下 `:active` | 微缩 `scale(0.985)` | 瞬时 |

```css
@keyframes appleEnter {
  from { opacity: 0; transform: translateY(10px) scale(0.992); }
  to   { opacity: 1; transform: translateY(0) scale(1); }
}
.animate-enter { animation: appleEnter 0.34s var(--ease-apple) forwards; }

.card-interactive:hover { transform: translateY(-3px); box-shadow: var(--shadow-card-hover); }
.card-interactive:active { transform: scale(0.985); }
```

### 剧场点击回弹 `.theater-burst`

点击任意动画插画/角色卡时，通过「移除 → 强制重排 → 重加」触发一次果冻弹：

```js
function triggerTheaterBounce(el) {
  el.classList.remove('theater-burst');
  void el.offsetWidth;          // 强制 reflow，重置动画
  el.classList.add('theater-burst');
}
```

```css
@keyframes theaterPop {
  0%   { transform: scale(1); }
  35%  { transform: scale(1.06) rotate(-1.5deg); }
  70%  { transform: scale(0.97) rotate(1deg); }
  100% { transform: scale(1) rotate(0deg); }
}
.theater-burst { animation: theaterPop 0.45s var(--ease-apple) !important; }
```

---

## 4.2 13 种纯 CSS 动画原语

所有插画动画都是 `@keyframes`，统一受 `@media (prefers-reduced-motion: reduce)` 保护。

| Class | 关键帧名 | 时长 | 视觉效果 | 典型场景 |
| :--- | :--- | :--- | :--- | :--- |
| `.anim-float` | `floatY` | `3.4s` | 上下漂浮 `-6px` | 人物主体、热气球、悬浮卡 |
| `.anim-float-slow` | `floatSlow` | `4.6s` | 斜向漂浮 `(3px,-5px)` | 弹幕气泡、云朵 |
| `.anim-blink` | `eyeBlink` | `4.4s` | 拟人眨眼（96% 处闭合） | 卡通眼睛 |
| `.anim-bob` | `bobBounce` | `2.6s` | 弹性上下律动 | 活泼角色、礼物盒 |
| `.anim-orbit` | `orbitSpin` | `14s` | 360° 匀速公转 | 雷达、星轨、齿轮 |
| `.anim-swing` | `swingPendulum` | `3.2s` | 钟摆 ±14deg | 提灯、怀表、天线 |
| `.anim-seesaw` | `tiltSeeSaw` | `3.8s` | 跷跷板 ±7deg | 天平、滑板、旗帜 |
| `.anim-tug` | `tugPull` | `2.2s` | 水平微幅 ±4px | 拔河、放大镜探查 |
| `.anim-breath` | `pulseBreath` | `3.2s` | 呼吸缩放 1→1.07 | 气球充气、暖灯光晕 |
| `.anim-twinkle` | `twinkleStar` | `2.4s` | 星芒闪烁 | 星星、信号点、火焰 |
| `.anim-beam` | `beamSweep` | `4.2s` | 聚光灯 ±22deg | 灯塔光束、舞台灯 |
| `.anim-needle` | `needleTwitch` | `3.0s` | 指针灵敏抖动 | 罗盘磁针、仪表盘 |
| `.anim-wave` | `waveBlink` | `2.2s` | 节律明暗脉冲 | 记忆槽位、信号灯 |

### 完整关键帧代码

```css
@keyframes floatY       { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-6px); } }
@keyframes floatSlow    { 0%,100% { transform: translate(0,0); } 50% { transform: translate(3px,-5px); } }
@keyframes swingPendulum{ 0%,100% { transform: rotate(-14deg); } 50% { transform: rotate(14deg); } }
@keyframes twinkleStar  { 0%,100% { opacity:.3; transform: scale(.8); } 50% { opacity:1; transform: scale(1.18); } }
@keyframes orbitSpin    { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
@keyframes pulseBreath  { 0%,100% { transform: scale(1); } 50% { transform: scale(1.07); } }
@keyframes bobBounce    { 0%,100% { transform: translateY(0); } 45% { transform: translateY(-5px); } 75% { transform: translateY(1px); } }
@keyframes tiltSeeSaw   { 0%,100% { transform: rotate(-7deg); } 50% { transform: rotate(7deg); } }
@keyframes beamSweep    { 0%,100% { transform: rotate(-22deg); opacity:.35; } 50% { transform: rotate(22deg); opacity:.72; } }
@keyframes tugPull      { 0%,100% { transform: translateX(-4px); } 50% { transform: translateX(4px); } }
@keyframes needleTwitch { 0%,100% { transform: rotate(-28deg); } 40% { transform: rotate(22deg); } 65% { transform: rotate(8deg); } 85% { transform: rotate(32deg); } }
@keyframes waveBlink    { 0%,100% { opacity:.28; } 50% { opacity:1; } }
@keyframes eyeBlink     { 0%,92%,100% { transform: scaleY(1); } 96% { transform: scaleY(.12); } }

.anim-float      { animation: floatY        3.4s ease-in-out infinite; }
.anim-float-slow { animation: floatSlow     4.6s ease-in-out infinite; }
.anim-swing      { animation: swingPendulum 3.2s ease-in-out infinite; }
.anim-twinkle    { animation: twinkleStar   2.4s ease-in-out infinite; }
.anim-orbit      { animation: orbitSpin      14s linear infinite; }
.anim-breath     { animation: pulseBreath   3.2s ease-in-out infinite; }
.anim-bob        { animation: bobBounce     2.6s ease-in-out infinite; }
.anim-seesaw     { animation: tiltSeeSaw    3.8s ease-in-out infinite; }
.anim-beam       { animation: beamSweep     4.2s ease-in-out infinite; }
.anim-tug        { animation: tugPull       2.2s ease-in-out infinite; }
.anim-needle     { animation: needleTwitch  3.0s ease-in-out infinite; }
.anim-wave       { animation: waveBlink     2.2s ease-in-out infinite; }
.anim-blink      { animation: eyeBlink      4.4s ease-in-out infinite;
                   transform-box: fill-box; transform-origin: center; }
```

### 无障保护（必须加）

```css
@media (prefers-reduced-motion: reduce) {
  .anim-float, .anim-float-slow, .anim-swing, .anim-twinkle,
  .anim-orbit, .anim-breath, .anim-bob, .anim-seesaw,
  .anim-beam, .anim-tug, .anim-needle, .anim-wave, .anim-blink {
    animation: none !important;
  }
}
```

---

## 4.3 两个关键技巧

1. **眨眼要设 `transform-box: fill-box`**：SVG 元素的 `transform-origin` 默认是视图原点，设成 `fill-box` 后 `scaleY` 才会绕眼睛自身中心缩放，否则会「翻到天上去」。

2. **公转/摇摆要手动设 `transform-origin`**：比如 `.anim-orbit` 转的是「指针绕表盘」，需要 `style="transform-origin: 95px 32px"`（SVG 坐标），否则整根线绕自身转。

3. **错峰延迟**：多个同类型元素一起动会整齐得假，给不同实例加 `animation-delay`（如 `0.3s / 0.6s / 0.9s`），制造自然的「错落感」。
