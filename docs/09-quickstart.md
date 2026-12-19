# 09 · 快速套用指南

> 30 秒上手。三步拿到完整 InkGlass UI 质感。

---

## 9.1 最小可运行骨架

新建任意工具/交互项目，套这个外壳：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>App Name · InkGlass UI</title>
  <style>
    /* ① 粘贴 docs/tokens.css 全部内容（含 :root + [data-theme="dark"]） */

    /* ② 基础重置（必加） */
    *, *::before, *::after { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    html, body {
      margin: 0; min-height: 100vh;
      background: var(--bg-canvas); color: var(--text-primary);
      font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "SF Pro Display", "Hiragino Sans GB", "Helvetica Neue", sans-serif;
      -webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale;
      overflow-x: clip;   /* 关键：不是 hidden */
    }

    /* ③ 按需引入组件：.glass-nav / .card / .btn / .badge / .theater-card / .bento-grid ... */
  </style>
</head>
<body>
  <div id="app" class="app-shell"></div>
  <script>
    // ① ThemeManager（放最顶）
    // ② StageCleanup（管理 setTimeout / requestAnimationFrame / keydown）
    // ③ StorageManager（带 try/catch 的安全 localStorage）
    // ④ AppState + 单一 render() 渲染管线
  </script>
</body>
</html>
```

---

## 9.2 三步套用流程

### 第一步：拿令牌

复制 `docs/tokens.css` 整份到你的 `<style>` 顶部。它包含：
- `:root` 浅色令牌
- `[data-theme="dark"]` 深色令牌
- 基础重置 + 字体栈
- 动画原语（13 种 `@keyframes` + 对应 class）
- 核心组件样式（`.card` / `.btn` / `.badge` / `.glass-nav` / `.theater-card` / 表单控件等）

### 第二步：挑组件

对照 `docs/05-components.md` 的「组件使用速查」表，挑你要的组件，把 HTML 结构 + CSS 抄过来。

### 第三步：接状态

用 `AppState` + `render()` 管线（见 `docs/07-js-architecture.md`），或你自己的框架状态管理 —— 令牌和组件样式是框架无关的。

---

## 9.3 最快验证法

直接改示例：打开 `examples/self-lab.html`，找到要的效果，右键「查看元素」复制对应的 class 与结构。

---

## 9.4 常见改法（照着改就够用）

| 想改什么 | 改哪里 |
| :--- | :--- |
| 主色（蓝 → 你的品牌色） | `:root` 的 `--sys-blue` 与 `--sys-blue-soft`（+ 深色块对应值） |
| 插画点缀色 | `--art-coral` 等五个 `--art-*` 变量 |
| 暖纸底色 | `--paper-tint` / `--paper-tint-2` |
| 卡片圆角 | `--radius-lg/md/sm` |
| 全局间距 | `.bento-grid` 的 `gap: 18px` |
| 动画节奏 | 各 `.anim-*` 的时长（如 `3.4s`） |

---

## 9.5 给 AI 协作用

如果你想让 AI 帮你按这套规范生成页面，把 `skills/inkglass-ui/SKILL.md` 挂进你的 Agent 系统，或直接对 AI 说：

> 「请用 InkGlass UI 规范实现：一个 X 页面，包含 A、B、C 三个模块，移动端优先，支持深浅色切换。规范见 skills/inkglass-ui/SKILL.md。」

AI 会按令牌、组件、动效规范产出，避免「AI 味」的千篇一律。
