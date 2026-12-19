# 07 · JS 架构：四个管理器 + 单一渲染管线

> 零框架。用四个「管理器」+ 一个状态对象 + 一个 `render()`，撑起整个单文件应用。这套骨架可直接复用到任何轻量 SPA。

---

## 7.1 总览

```
AppState（状态对象）
   │
   ├─ ThemeManager      深浅色主题（脚本顶部初始化）
   ├─ StorageManager    记录持久化（localStorage 安全封装）
   ├─ QuestionPoolManager  题库防重复抽题引擎
   └─ StageCleanup      定时器/RAF/键盘监听统一清理
   │
   └─ render() ── 单一渲染管线（view 驱动）
        ├─ renderLobby / renderHistory / renderSource
        ├─ renderStage（12 项实验入口分发）
        └─ renderReport
```

---

## 7.2 ThemeManager（深浅色主题）

**必须放在脚本最顶部**，避免首屏闪烁。

```js
const ThemeManager = {
  isDark() { return document.documentElement.getAttribute('data-theme') === 'dark'; },
  apply(theme) {
    if (theme === 'dark') document.documentElement.setAttribute('data-theme', 'dark');
    else document.documentElement.removeAttribute('data-theme');
  },
  init() {
    // 1. 优先读 localStorage 用户偏好
    // 2. 无偏好则跟随系统 prefers-color-scheme
    // 3. 监听系统主题变化（仅在用户未手动设置时跟随）
  },
  toggle() {
    const next = this.isDark() ? 'light' : 'dark';
    this.apply(next);
    try { localStorage.setItem(THEME_STORAGE_KEY, next); } catch (e) {}
    if (typeof render === 'function') render();
  }
};
```

**关键点**：主题是「`<html data-theme="dark">`」属性，不是 `body` class。CSS 用 `[data-theme="dark"]` 选择器覆盖 `:root` 变量。

---

## 7.3 StorageManager（安全持久化）

**核心：带 try/catch + 内存回退**，防止隐私模式/配额超限导致 `localStorage` 抛异常。

```js
const StorageManager = {
  mem: {},                       // 内存回退缓存
  loadAll() {
    try { return JSON.parse(localStorage.getItem(STORAGE_KEY)) || {}; }
    catch (e) { return this.mem; }   // 失败退回内存
  },
  saveAll(obj) {
    this.mem = obj;
    try { localStorage.setItem(STORAGE_KEY, JSON.stringify(obj)); } catch (e) {}
  },
  addRecord(testId, payload) {
    const rec = {
      id: `${testId}_${Date.now()}_${Math.random().toString(36).slice(2,6)}`, // 唯一 ID
      testId, runNumber: list.length + 1, timestamp: Date.now(), ...payload
    };
    // ...
  },
  getAllRecent(limit = 8) { /* 跨 testId 合并 + 按时间倒序 */ },
  clearAll() { /* 同时清 QuestionPoolManager */ }
};
```

**记录 ID 生成**：`testId + 时间戳 + 随机段`，保证多轮记录可精确回溯（报告页靠它定位「对比记录」）。

---

## 7.4 QuestionPoolManager（防重复抽题引擎）

这是「多轮测试不重复出题」的核心，两个方法：

### `draw(poolKey, fullBank, count)` —— 普通题库

```js
draw(poolKey, fullBank, count) {
  const seen = /* 已抽过的 id 集合 */;
  const last = /* 上一轮抽的 id 集合 */;
  let unseen = fullBank.filter(i => !seen.has(i.id));
  if (unseen.length >= count) {
    chosen = shuffle(unseen).slice(0, count);          // 正常抽
  } else {
    cycled = true;
    // 剩余不足：先取完未测，再补足，且尽量避开上一轮刚答过的
    const refill = fullBank.filter(i => !last.has(i.id));
    chosen = shuffle([...unseen, ...refill.slice(0, need)]);
  }
  // 持久化 seen/last
}
```

### `drawStratified(poolKey, fullBank, perDim)` —— 心理量表分层抽题

按 `i.d`（维度）分组，**每个维度各自独立抽 perDim 道**，保证：
- 两轮间 100% 不重复；
- 各维度计分严格均衡（不会某次全抽到同一维度）。

**用途**：认知实验（沃森、斯特鲁普等）用 `draw`；人格量表（MBTI、大五、依恋等）用 `drawStratified`。

---

## 7.5 StageCleanup（定时器/RAF/键盘统一清理）

**这是防「幽灵定时器」的关键**：单文件应用里切换视图时，上一屏的 `setTimeout` 若不清理，会在新视图里「回火」引发 bug。

```js
const StageCleanup = {
  timers: new Set(), rafs: new Set(), keyHandler: null,
  setTimeout(fn, ms) {
    const id = window.setTimeout(() => { this.timers.delete(id); fn(); }, ms);
    this.timers.add(id); return id;
  },
  requestAnimationFrame(fn) {
    const id = window.requestAnimationFrame(ts => { this.rafs.delete(id); fn(ts); });
    this.rafs.add(id); return id;
  },
  bindKeydown(fn) { this.unbindKeydown(); this.keyHandler = fn; window.addEventListener('keydown', fn); },
  clearAll() {
    this.timers.forEach(id => clearTimeout(id)); this.timers.clear();
    this.rafs.forEach(id => cancelAnimationFrame(id)); this.rafs.clear();
    this.unbindKeydown();
  }
};
```

**铁律**：实验代码里**永远用 `StageCleanup.setTimeout` 而不是裸 `window.setTimeout`**。每个导航函数（`goLobby` / `startTest` / `openReport` 等）第一步就 `StageCleanup.clearAll()`。

---

## 7.6 AppState + 单一 render 管线

```js
const AppState = {
  view: 'lobby',            // 'lobby' | 'history' | 'source' | 'stage' | 'report'
  activeTestId: null,
  filterCat: 'all',
  reportRecordId: null,
  compareRecordId: null,    // 报告页「历史对比」选中的记录
  stageData: null,          // 进行中实验的运行时状态
  // ... 各种 UI 瞬态
};

function render() {
  const app = document.getElementById('app');
  if      (AppState.view === 'lobby')   app.innerHTML = renderLobby();
  else if (AppState.view === 'history') app.innerHTML = renderHistory();
  else if (AppState.view === 'source')  app.innerHTML = renderSource();
  else if (AppState.view === 'stage')   app.innerHTML = renderStage();
  else { app.innerHTML = renderReport(); bindTooltips(); }
}
```

**核心理念**：**状态驱动、整页重绘**。所有交互只改 `AppState`，然后调 `render()` 整页重绘。因为内容量小、零框架，整页 `innerHTML` 重绘足够快，且避免了「局部 DOM 不同步」的 bug。

**事件绑定方式**：模板字符串里直接 `onclick="goLobby()"` 内联绑定（函数挂到 `window` 全局），简单可靠，适合单文件。

---

## 7.7 实验模块结构（12 项统一模式）

每项实验遵循「init → render → 交互回调 → 结算存记录 → 跳报告」五段：

```js
// 以沃森为例
function initWason() {
  const puzzle = pickRandom(WASON_PUZZLES);      // 随机选题库
  AppState.stageData = { puzzle, guesses: [], ... };
}
function renderWasonStage() {
  // 渲染专注顶栏 + 输入框 + 提交按钮
}
// 结算：
StorageManager.addRecord('wason', { result, ... });
openReport('wason', rec.id);
```

**统一约定**：
- `init*()` 负责初始化运行时状态到 `AppState.stageData`。
- `render*Stage()` 负责把 `stageData` 画成 HTML。
- 定时器/键盘监听全部走 `StageCleanup`。
- 结束统一 `StorageManager.addRecord` + `openReport`。

---

## 7.8 复用这套骨架的最小清单

新建项目时，从示例里抄这四样就够了：

1. `ThemeManager`（脚本顶部）
2. `StageCleanup`（所有 setTimeout/RAF/keydown 的替代）
3. `StorageManager`（安全 localStorage）
4. `AppState` + `render()` 单一渲染管线

其余（题库引擎、图表 SVG 生成器）按需取用。
