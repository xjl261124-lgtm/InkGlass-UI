# InkGlass UI · 墨纸玻璃设计系统

> **Apple HIG Precision × Editorial Kinetic Paper**
> 一套**零依赖、可套用任何前端方向的单文件 UI 设计语言**——工具类产品、数据看板、知识社区、个人主页、交互实验皆可直接套用。

![badge](https://img.shields.io/badge/zero--dependency-single--file-2F80ED) ![badge](https://img.shields.io/badge/light%2Fdark-adaptive-1D1D1F) ![badge](https://img.shields.io/badge/pure-CSS%2FSVG-34C787)

---

## 这是什么

InkGlass UI 是一套**可以直接套用的前端视觉设计系统**：严格的设计令牌（Design Tokens）、组件库与动效规范，不绑定任何具体业务，任何方向的前端项目都能直接套用。

作为这套系统的落地验证，我们用 InkGlass 做了一个完整的单文件产品 **`Self Lab · 自我观测实验室`**（12 项心理/认知实验）：

![Self Lab · 自我观测实验室](docs/assets/self-lab.png)

它把两套看似对立的视觉基因拧成一股：

- **Glass（玻璃 · 理性精密）**：继承 Apple Human Interface Guidelines 的克制容器秩序——毛玻璃导航、纯白/深空灰 Bento 卡片、漫反射柔光阴影、等宽数字排版、物理弹簧曲线。
- **Ink & Paper（墨纸 · 温度趣味）**：用黑白纤细几何线稿画 UI 图标，用暖纸底色承载会呼吸、眨眼、摇摆的纯 CSS/SVG 动态插画与差异化角色图鉴。

**核心卖点一句话**：*界面极静、舞台极活* —— 控件克制无噪，把情绪与色彩全留给插画舞台与核心结果。

---

## 快速开始

三种用法，从轻到重：

1. **只想拿配色和变量** → 直接复制 `docs/tokens.css`，粘贴到你的 `<style>` 里，用 `var(--bg-card)` 这类变量写样式。
2. **想要完整组件质感** → 读 `docs/09-quickstart.md`，里面是「最小可运行骨架 + 复制粘贴流程」。
3. **交给 AI 帮你套** → 把 `skills/inkglass-ui/SKILL.md` 挂进你的 Agent/Skill 系统，让 AI 按规范生成页面。

在线预览完整示例：直接双击打开 `examples/self-lab.html`（零依赖，无 CDN，断网也能跑）。

---

## 目录结构

```text
InkGlass-UI/
├── README.md                          # 你正在看的这份总览
├── docs/
│   ├── 01-philosophy.md               # 设计哲学：命名由来 + 五大原则
│   ├── 02-design-tokens.md            # 完整令牌系统（色彩/阴影/圆角/缓动全表）
│   ├── 03-typography-spacing.md       # 字体、数字纪律、同心圆角、空间网格
│   ├── 04-motion-system.md            # 物理动效 + 13 种纯 CSS 动画原语（含关键帧）
│   ├── 05-components.md               # 组件库：每个组件的结构与用法详解
│   ├── 06-icon-system.md              # 黑白线条 SVG 图标规范 + 12 图标拆解
│   ├── 07-js-architecture.md          # JS 架构：主题/清理/存储/抽题/render 管线
│   ├── 08-responsive-mobile.md        # 响应式断点 + 移动端陷阱规避
│   ├── 09-quickstart.md               # 快速套用指南（最小骨架）
│   └── tokens.css                     # 抽离出的独立 CSS 令牌 + 基础组件
├── skills/
│   └── inkgass-ui/
│       └── SKILL.md                   # AI 协作 Skill（让 Agent 按规范生成页面）
└── examples/
    └── self-lab.html                  # Self Lab 完整单文件示例（零依赖）
```

---

## 五大核心原则

| 原则 | 一句话 | 落地表现 |
| :--- | :--- | :--- |
| **1. 界面极静，舞台极活** | 控件克制无噪，情绪留给插画与结果 | 顶栏与图标统一极简黑白线稿；动画集中嵌入卡片微插画条与报告剧场卡 |
| **2. 叙事优先，拒绝冰冷堆表** | 用「角色 + 数据胶囊」替代仪表盘 | 报告页移除冗余四格 KPI 与传统折线/雷达大图，以专属动画剧场卡开篇 |
| **3. 零干扰专注心流** | 进入任务后剥离一切导航杂音 | 3 栏极简专注顶栏 + 居中卡片舞台 + 严格定时器/事件监听清理 |
| **4. 移动端一等公民** | 长图鉴与表单单手流畅可用 | 吸顶毛玻璃预览栏、`3→2→1` Bento 网格、iOS 风格大触控键 |
| **5. 零外部依赖与本地隐私** | 不依赖 CDN/外链/后端 | 全量内联 CSS Tokens、原生 JS、内联 SVG、`localStorage` 持久化 |

---

## 配色速览

| 语义 | 变量 | 浅色 | 深色 |
| :--- | :--- | :--- | :--- |
| 画布底层 | `--bg-canvas` | `#F5F5F7` | `#000000` |
| 卡片表层 | `--bg-card` | `#FFFFFF` | `#1C1C1E` |
| 墨水主线（插画笔触） | `--ink` | `#1D1D1F` | `#F2F2F7` |
| 暖纸舞台底 | `--paper-tint` | `#F7F6F2` | `#232326` |
| 编辑部珊瑚 | `--art-coral` | `#FF6B57` | `#FF7A68` |
| 系统蓝（主交互） | `--sys-blue` | `#007AFF` | `#0A84FF` |

> 完整 30+ 变量见 `docs/02-design-tokens.md`；五种编辑部套色（珊瑚/天蓝/琥珀/鼠尾草/丁香）用于插画点缀。

---

## 设计令牌速览（可直接复制）

完整版在 `docs/tokens.css`，这里是最常用的核心：

```css
:root {
  --bg-canvas: #F5F5F7;      --bg-card: #FFFFFF;
  --bg-secondary: #F2F2F7;   --bg-tertiary: #E5E5EA;
  --border-hairline: rgba(0,0,0,0.06);
  --border-strong:   rgba(0,0,0,0.13);

  --text-primary: #1D1D1F;   --text-secondary: #6E6E73;  --text-tertiary: #86868B;

  --sys-blue: #007AFF;       --sys-blue-soft: rgba(0,122,255,0.10);
  --sys-green: #34C759;      --sys-red: #FF3B30;

  --ink: #1D1D1F;            --paper-tint: #F7F6F2;       --paper-tint-2: #F0EFEA;
  --art-coral: #FF6B57;      --art-sky: #2F80ED;          --art-amber: #F5B74F;
  --art-sage: #34C787;       --art-lilac: #9B7BF7;

  --shadow-card: 0 4px 24px rgba(0,0,0,0.04), 0 1px 2px rgba(0,0,0,0.03);
  --shadow-card-hover: 0 12px 32px rgba(0,0,0,0.08), 0 2px 6px rgba(0,0,0,0.04);

  --ease-apple: cubic-bezier(0.22, 1, 0.36, 1);
  --radius-lg: 24px;  --radius-md: 18px;  --radius-sm: 14px;  --radius-pill: 9999px;
}
```

---

## 使用许可与贡献

- 本项目为自己复用而整理，可直接用于你的任何个人/商业前端项目，无需署名。
- 示例 `examples/self-lab.html` 中的心理量表参考了开源社区项目（已在源码 `TEST_SOURCES` 内逐条标注出处），学术引用保留原作者署名。
- 想改设计令牌，只动 `:root` / `[data-theme="dark"]` 两个块即可全站生效。

---

*示例作品 `Self Lab · 自我观测实验室` 为单文件实现（零依赖），逐项拆解后沉淀为本套可复用规范。*
