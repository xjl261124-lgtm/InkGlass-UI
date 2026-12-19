# 05 · 组件库详解

> 每个组件给「HTML 结构 + 关键 CSS + 何时用」。所有组件默认继承 `docs/tokens.css` 里的变量。

---

## 5.1 毛玻璃双态顶栏（Glass Navigation）

全站导航分两态，**同一套 `.glass-nav` 外壳，两种内部布局**。

### 外壳（两种态共用）

```css
.glass-nav {
  position: sticky; top: 0; z-index: 40;
  background: var(--bg-glass);
  backdrop-filter: saturate(180%) blur(20px);
  -webkit-backdrop-filter: saturate(180%) blur(20px);
  border-bottom: 1px solid var(--border-hairline);
}
```

### 大厅态（品牌 + 统计胶囊 + 主题切换）

```html
<header class="glass-nav">
  <div class="nav-inner">
    <div class="brand" onclick="goLobby()">
      <div class="brand-icon"><!-- 品牌 SVG --></div>
      <div>
        <span class="brand-title">Self Lab</span>
        <span class="brand-sub">自我观测实验室</span>
      </div>
    </div>
    <div class="nav-actions">
      <button class="pill-stat tnum" onclick="openHistory()">
        <span>已观测</span><strong>12</strong><span>次</span> ›
      </button>
      <button class="icon-btn" onclick="ThemeManager.toggle()">🌙</button>
    </div>
  </div>
</header>
```

```css
.nav-inner { max-width: 1120px; margin: 0 auto; padding: 0 20px; height: 58px; display: flex; align-items: center; justify-content: space-between; }
.brand-icon { width: 34px; height: 34px; border-radius: 10px; background: var(--bg-card); border: 1.25px solid var(--border-strong); }
```

### 专注舞台态（退出 + 标题进度 + 步数倒计时）

```css
.stage-nav-inner {
  max-width: 820px; margin: 0 auto; padding: 0 18px; height: 54px;
  display: grid; grid-template-columns: 84px 1fr 96px; align-items: center; gap: 10px;
}
```

```html
<div class="stage-nav-inner">
  <button class="btn btn-secondary btn-sm" onclick="exit()">‹ 退出</button>
  <div class="stage-center-bar">
    <span class="stage-title-sm">沃森 2-4-6 确认偏误</span>
    <div class="progress-track"><div class="progress-fill" style="width:40%"></div></div>
  </div>
  <div class="tnum" style="text-align:right">3 / 12</div>
</div>
```

**要点**：专注态**没有品牌、没有主题切换、没有统计入口** —— 这就是「零干扰心流」。

---

## 5.2 按钮体系

### 三级按钮

```css
.btn { padding: 11px 22px; border-radius: var(--radius-pill); font-size: 14px; font-weight: 600; }
.btn-primary   { background: var(--sys-blue); color: #fff; box-shadow: 0 2px 10px rgba(0,122,255,0.24); }
.btn-secondary { background: var(--bg-secondary); color: var(--text-primary); }
.btn-danger-soft { background: var(--sys-red-soft); color: var(--sys-red); }
.btn-sm { padding: 7px 14px; font-size: 13px; }
.btn:active:not(:disabled) { transform: scale(0.97); }
.btn:disabled { opacity: 0.4; cursor: not-allowed; }
```

### 圆形图标按钮

```css
.icon-btn { width: 34px; height: 34px; border-radius: var(--radius-pill); border: 1px solid var(--border-hairline); background: var(--bg-secondary); }
.icon-btn:active { transform: scale(0.92); }
```

### 统计胶囊（可点击，带 active 态）

```css
.pill-stat { padding: 6px 12px; border-radius: var(--radius-pill); background: var(--bg-secondary); border: 1px solid var(--border-hairline); font-size: 12px; }
.pill-stat.active { background: var(--sys-blue-soft); border-color: rgba(0,122,255,0.28); color: var(--sys-blue); }
```

---

## 5.3 徽章（Badge）

```css
.badge { padding: 4px 10px; border-radius: var(--radius-pill); font-size: 11.5px; font-weight: 600; }
.badge-neutral { background: var(--bg-secondary); color: var(--text-secondary); }
.badge-blue    { background: var(--sys-blue-soft); color: var(--sys-blue); }
.badge-green   { background: var(--sys-green-soft); color: var(--sys-green); }
.badge-orange  { background: var(--sys-orange-soft); color: var(--sys-orange); }
.badge-red     { background: var(--sys-red-soft); color: var(--sys-red); }
.badge-indigo  { background: var(--sys-indigo-soft); color: var(--sys-indigo); }
```

**规律**：徽章 = `语义色 -soft` 做底 + `语义色` 做字。用于「分类标签、时长、状态」。

---

## 5.4 Apple 分段筛选栏

```html
<div class="segmented-wrap">
  <button class="seg-btn active">全部 (12)</button>
  <button class="seg-btn">人格心理 (5)</button>
  <button class="seg-btn">认知实验 (3)</button>
</div>
```

```css
.segmented-wrap { display: inline-flex; gap: 4px; padding: 4px; border-radius: 16px; background: var(--bg-secondary); border: 1px solid var(--border-hairline); }
.seg-btn { padding: 8px 14px; border-radius: 12px; font-size: 13px; font-weight: 600; color: var(--text-secondary); }
.seg-btn.active { background: var(--bg-card); color: var(--text-primary); box-shadow: 0 2px 8px rgba(0,0,0,0.08); }
```

---

## 5.5 卡片体系

### 基础卡

```css
.card {
  background: var(--bg-card);
  border: 1px solid var(--border-hairline);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-card);
}
```

### 可交互卡（悬停上浮）

```css
.card-interactive { transition: transform .24s var(--ease-apple), box-shadow .24s, border-color .24s; cursor: pointer; }
.card-interactive:hover { transform: translateY(-3px); box-shadow: var(--shadow-card-hover); border-color: var(--border-strong); }
.card-interactive:active { transform: scale(0.985); }
```

---

## 5.6 Bento 矩阵 + 实验卡 + 微插画条

### 独立展示卡（跨 2 列，左文案右舞台）

```html
<div class="card card-interactive showcase-card">
  <div>
    <h2>今日大脑微剧场</h2>
    <div class="showcase-pills">
      <button class="sc-pill active">场景一</button>
      <button class="sc-pill">场景二</button>
    </div>
    <button class="btn btn-primary">进入</button>
  </div>
  <div class="showcase-stage"><!-- 大画幅动画插画 --></div>
</div>
```

```css
.showcase-card { grid-column: span 2; padding: 22px 24px; background: linear-gradient(135deg, var(--paper-tint) 0%, var(--bg-card) 100%); display: grid; grid-template-columns: 1.05fr 0.95fr; min-height: 290px; }
.showcase-stage { height: 196px; border-radius: var(--radius-md); background: var(--bg-card); }
.sc-pill.active { background: var(--text-primary); color: var(--bg-card); }
```

### 标准实验卡（顶 → 中 → 动画条 → 页脚）

```html
<div class="card card-interactive exp-card" onclick="startTest('wason')">
  <div>
    <div class="exp-card-top">
      <div class="line-icon-box"><!-- 黑白线稿图标 --></div>
      <div class="exp-meta-tags">
        <span class="code-tag tnum">EXP-01 · 认知实验</span>
        <span class="badge badge-neutral tnum">约 1–2 分钟</span>
      </div>
    </div>
    <h2 class="exp-title">沃森 2-4-6 确认偏误</h2>
    <p class="exp-desc">内置 3 套隐藏规则题库轮换……</p>
  </div>
  <div>
    <div class="card-art-strip"><!-- 76px 动画微插画 --></div>
    <div class="exp-footer">
      <span class="badge badge-blue">最近：第 3 次</span>
      <span class="exp-cta">开始 ›</span>
    </div>
  </div>
</div>
```

```css
.exp-card { padding: 20px 20px 16px; display: flex; flex-direction: column; justify-content: space-between; min-height: 310px; }
.card-art-strip { height: 76px; border-radius: var(--radius-sm); background: var(--paper-tint); border: 1px solid var(--border-hairline); }
.card-interactive:hover .card-art-strip { background: var(--paper-tint-2); transform: scale(1.015); }
```

**卡片结构四段式**：图标+编号 → 标题+简介 → 动画条（情绪）→ 页脚（状态+CTA）。这是实验类卡片的黄金模板。

---

## 5.7 叙事型报告剧场卡（Story-First Report）

```html
<section class="theater-card">
  <div class="theater-grid">
    <div class="theater-canvas" onclick="bounce(this)">
      <!-- 280px 专属动画角色画布 -->
      <span class="theater-hint">点击互动</span>
    </div>
    <div>
      <h2>你是「逆向侦探 · 福尔斯」</h2>
      <p>核心诊断：擅长搜寻反例划定边界……</p>
      <div class="dim-chip-row">
        <span class="dim-chip">证伪率 87%</span>
        <span class="dim-chip">反例搜索 5 次</span>
      </div>
      <div class="chart-header"><select class="apple-select">...</select></div>
    </div>
  </div>
</section>
```

```css
.theater-card { padding: 24px 26px; border-radius: var(--radius-lg); background: linear-gradient(135deg, var(--paper-tint) 0%, var(--bg-card) 72%); }
.theater-grid { display: grid; grid-template-columns: 280px 1fr; align-items: center; gap: 24px; }
.theater-canvas { height: 210px; border-radius: var(--radius-md); background: var(--bg-card); }
.dim-chip { padding: 6px 12px; border-radius: var(--radius-pill); background: var(--bg-secondary); font-size: 12.5px; font-weight: 600; }
```

---

## 5.8 表单与输入

### 大输入框（中心对齐，聚焦蓝圈）

```css
.apple-input { width: 100%; padding: 14px 10px; border-radius: var(--radius-sm); border: 1.5px solid var(--border-hairline); background: var(--bg-secondary); font-size: 20px; font-weight: 600; text-align: center; }
.apple-input:focus { background: var(--bg-card); border-color: var(--sys-blue); box-shadow: 0 0 0 4px var(--sys-blue-soft); }
```

### 单选项卡（带圆形 radio）

```html
<button class="option-card selected">
  <span class="option-radio"></span>
  <span>任意严格递增的三个数</span>
</button>
```

```css
.option-card { padding: 14px 16px; border-radius: var(--radius-md); border: 1.5px solid var(--border-hairline); background: var(--bg-secondary); }
.option-card.selected { background: var(--sys-blue-soft); border-color: var(--sys-blue); }
.option-card.selected .option-radio { background: var(--sys-blue); }
.option-card.selected .option-radio::after { content:""; width:6px; height:6px; border-radius:50%; background:#fff; }
```

### Likert 5 点量表

```css
.likert-btn { display: flex; justify-content: space-between; padding: 14px 18px; border-radius: var(--radius-md); background: var(--bg-secondary); }
.likert-btn.chosen { background: var(--sys-blue-soft); border-color: var(--sys-blue); color: var(--sys-blue); }
```

### 信心滑块（Apple Range）

```css
.apple-range { -webkit-appearance: none; width: 100%; height: 6px; border-radius: var(--radius-pill); background: var(--bg-tertiary); }
.apple-range::-webkit-slider-thumb { -webkit-appearance: none; width: 24px; height: 24px; border-radius: 50%; background: var(--bg-card); border: 2px solid var(--sys-blue); box-shadow: 0 2px 8px rgba(0,0,0,0.18); }
```

---

## 5.9 交互实验专用组件

### 斯特鲁普网格

```css
.stroop-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }
.stroop-btn { padding: 16px 10px; border-radius: var(--radius-sm); background: var(--bg-secondary); }
.stroop-btn:active { transform: scale(0.95); }
```

### 工作记忆数字槽位 + iOS 数字键盘

```css
.digit-slots { display: flex; flex-wrap: wrap; justify-content: center; gap: 8px; }
.digit-slot { width: 42px; height: 52px; border-radius: 12px; background: var(--bg-secondary); font-size: 22px; }
.digit-slot.filled { border-color: var(--sys-blue); background: var(--sys-blue-soft); }
.ios-keypad { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; max-width: 300px; margin: 0 auto; }
.ios-key { height: 52px; border-radius: var(--radius-sm); background: var(--bg-secondary); font-size: 21px; }
.ios-key.confirm { background: var(--sys-blue); color: #fff; }
```

### PVT 专注靶区

```css
.pvt-stage { height: 260px; border-radius: var(--radius-md); background: var(--bg-secondary); cursor: pointer; }
.pvt-stage.cue-active { background: var(--bg-card); border-color: var(--sys-blue); box-shadow: 0 0 0 4px var(--sys-blue-soft); }
```

---

## 5.10 报告模块组件

### 深度报告 Bento 面板

```css
.bento-panel { padding: 20px 22px; border-radius: var(--radius-md); background: var(--bg-card); border: 1px solid var(--border-hairline); box-shadow: var(--shadow-card); }
.bento-panel.soft-tint { background: var(--bg-secondary); box-shadow: none; }
```

### 语录框（左蓝线）

```css
.quote-callout { padding: 18px 22px; border-radius: var(--radius-md); background: var(--bg-secondary); border-left: 3.5px solid var(--sys-blue); font-size: 16px; font-weight: 600; }
```

### 相似度进度条

```css
.match-bar-track { height: 8px; border-radius: var(--radius-pill); background: var(--bg-tertiary); overflow: hidden; }
.match-bar-fill { height: 100%; background: var(--sys-blue); }
```

### 双侧量表条（带中点刻度）

```css
.gauge-bar-track { position: relative; height: 8px; border-radius: var(--radius-pill); background: var(--bg-tertiary); overflow: visible; }
.gauge-mid-tick { position: absolute; top: -3px; bottom: -3px; left: 50%; width: 1.5px; background: var(--text-tertiary); }
```

### 项目符号列表（蓝点/橙点/绿点变体）

```css
.bullet-list li::before { content:""; width: 5px; height: 5px; border-radius: 50%; background: var(--sys-blue); }
.bullet-list.warn li::before { background: var(--sys-orange); }
.bullet-list.good li::before { background: var(--sys-green); }
```

---

## 5.11 吸顶毛玻璃预览栏（图鉴入口）

```css
.mbti-char-preview-bar {
  position: sticky; top: 62px; z-index: 25;
  padding: 12px 16px; border-radius: var(--radius-md);
  background: var(--bg-tooltip);
  backdrop-filter: saturate(180%) blur(18px);
  border: 1px solid var(--border-strong); box-shadow: var(--shadow-card);
}
```

**作用**：向下滚动点击角色卡时，解读内容始终停在视野顶部，不用往返滑动。

### MBTI 阵营分带 + 角色格

```html
<div class="mbti-roster">
  <div class="mbti-family-band fam-nt">
    <div class="mbti-family-head">
      <span class="mbti-family-title">NT · 理性者</span>
      <span>4 位</span>
    </div>
    <div class="mbti-char-grid">
      <div class="mbti-char-tile" data-code="INTJ">...</div>
      <!-- ×4 -->
    </div>
  </div>
  <!-- ×4 阵营 -->
</div>
```

```css
.mbti-family-band { border-radius: var(--radius-md); padding: 14px 16px 16px; border: 1px solid var(--border-hairline); }
.mbti-family-band.fam-nt { background: var(--fam-nt-bg); }
.mbti-char-grid { display: grid; grid-template-columns: repeat(4, minmax(0,1fr)); gap: 10px; }
.mbti-char-tile { background: var(--bg-card); border: 1.5px solid transparent; border-radius: var(--radius-sm); }
.mbti-char-tile.active { border-color: var(--sys-blue); box-shadow: 0 0 0 3px var(--sys-blue-soft); }
```

---

## 5.12 内联毛玻璃确认框（替代原生 alert/confirm）

```html
<div id="confirm-modal" class="modal-backdrop">
  <div class="card modal-sheet animate-enter">
    <h3>确认清空记录？</h3>
    <p>此操作将永久清除本地保存的历史观测数据。</p>
    <div style="display:flex; gap:10px;">
      <button class="btn btn-secondary" style="flex:1">取消</button>
      <button class="btn btn-danger-soft" style="flex:1">确认清空</button>
    </div>
  </div>
</div>
```

```css
.modal-backdrop { position: fixed; inset: 0; z-index: 60; background: rgba(0,0,0,0.36); backdrop-filter: blur(8px); display: none; align-items: center; justify-content: center; }
.modal-backdrop.open { display: flex; }
.modal-sheet { width: 100%; max-width: 340px; padding: 24px; text-align: center; }
```

---

## 5.13 组件使用速查

| 想要的效果 | 用什么 |
| :--- | :--- |
| 顶部导航（带品牌） | `.glass-nav` + `.nav-inner` |
| 专注流程顶部 | `.glass-nav` + `.stage-nav-inner` |
| 主要操作按钮 | `.btn btn-primary` |
| 次要/取消 | `.btn btn-secondary` |
| 危险操作 | `.btn btn-danger-soft` |
| 分类标签 | `.badge badge-*` |
| 分类筛选 | `.segmented-wrap` + `.seg-btn` |
| 普通卡片 | `.card` |
| 可点卡片 | `.card card-interactive` |
| 实验/产品卡 | `.exp-card`（含四段式结构） |
| 插画动画条 | `.card-art-strip` |
| 报告开篇 | `.theater-card` + `.theater-grid` |
| 报告模块 | `.bento-panel` / `.bento-2col` / `.bento-3col` |
| 输入 | `.apple-input` |
| 单选 | `.option-card` |
| 评分 | `.likert-btn` |
| 滑块 | `.apple-range` |
| 确认框 | `.modal-backdrop` |
