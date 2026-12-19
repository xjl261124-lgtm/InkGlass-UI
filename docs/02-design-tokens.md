# 02 · 设计令牌系统（Design Tokens）

> 所有颜色、阴影、圆角、缓动都收敛为 CSS 自定义属性。**改设计只动令牌，全站生效。**

---

## 2.1 色彩体系总览

InkGlass 采用 **4 层表面层级 + 暖纸插画层 + Apple 系统语义色 + 编辑部套色 + 语义区分色** 五类令牌。

### A. 表面层级（4 层中性灰，建立纵深）

| 层级 | 变量 | 浅色 | 深色 | 用途 |
| :--- | :--- | :--- | :--- | :--- |
| 画布底层 | `--bg-canvas` | `#F5F5F7` | `#000000` | 全局页面底色 |
| 卡片表层 | `--bg-card` | `#FFFFFF` | `#1C1C1E` | Bento 卡片、主舞台 |
| 次级容器 | `--bg-secondary` | `#F2F2F7` | `#2C2C2E` | 胶囊、选项底、次级按钮 |
| 三级悬停 | `--bg-tertiary` | `#E5E5EA` | `#3A3A3C` | 进度轨底、Hover 态 |

### B. 玻璃与悬浮层

| 变量 | 浅色 | 深色 | 说明 |
| :--- | :--- | :--- | :--- |
| `--bg-glass` | `rgba(245,245,247,0.78)` | `rgba(20,20,22,0.80)` | 毛玻璃顶栏，配 `blur(20px) saturate(180%)` |
| `--bg-tooltip` | `rgba(255,255,255,0.92)` | `rgba(36,36,38,0.94)` | 吸顶预览卡、悬浮提示、图表 tooltip |

### C. 描边（两级）

| 变量 | 浅色 | 深色 | 用途 |
| :--- | :--- | :--- | :--- |
| `--border-hairline` | `rgba(0,0,0,0.06)` | `rgba(255,255,255,0.10)` | 卡片/分隔线默认细描边 |
| `--border-strong` | `rgba(0,0,0,0.13)` | `rgba(255,255,255,0.20)` | 图标盒、Hover 态边界 |

### D. 文字三级

| 变量 | 浅色 | 深色 | 用途 |
| :--- | :--- | :--- | :--- |
| `--text-primary` | `#1D1D1F` | `#F5F5F7` | 主标题、正文 |
| `--text-secondary` | `#6E6E73` | `#98989D` | 辅助说明 |
| `--text-tertiary` | `#86868B` | `#636366` | 弱化信息、时间戳 |

### E. Apple 系统语义色（主交互 + 状态）

每个语义色都配一个 `-soft` 浅底版，用于「色块底 + 深色文字」的胶囊/徽章。

| 语义 | 主色变量 | 浅色 | 深色 | 软底变量 |
| :--- | :--- | :--- | :--- | :--- |
| 蓝（主交互） | `--sys-blue` | `#007AFF` | `#0A84FF` | `--sys-blue-soft` |
| 绿（成功/安全） | `--sys-green` | `#34C759` | `#30D158` | `--sys-green-soft` |
| 橙（警告） | `--sys-orange` | `#FF9500` | `#FF9F0A` | `--sys-orange-soft` |
| 红（危险/错误） | `--sys-red` | `#FF3B30` | `#FF453A` | `--sys-red-soft` |
| 靛（次要强调） | `--sys-indigo` | `#5856D6` | `#5E5CE6` | `--sys-indigo-soft` |

### F. 墨纸插画层 + 编辑部套色

| 变量 | 浅色 | 深色 | 用途 |
| :--- | :--- | :--- | :--- |
| `--ink` | `#1D1D1F` | `#F2F2F7` | SVG 线条插画主笔触 |
| `--paper-tint` | `#F7F6F2` | `#232326` | 插画微剧场温暖底色 |
| `--paper-tint-2` | `#F0EFEA` | `#2C2C30` | 插画条 Hover 态 |
| `--art-coral` | `#FF6B57` | `#FF7A68` | 珊瑚（风险/情感） |
| `--art-sky` | `#2F80ED` | `#4DA3FF` | 天蓝（理性/科技） |
| `--art-amber` | `#F5B74F` | `#FFC466` | 琥珀（直觉/光芒） |
| `--art-sage` | `#34C787` | `#45D99B` | 鼠尾草（成长/警觉） |
| `--art-lilac` | `#9B7BF7` | `#B096FF` | 丁香（潜意识/反差） |

> **编辑部套色的用法**：只在插画点缀里出现（`fill-opacity: 0.25` 的色块 + 描边），绝不用来做功能按钮的主色。功能按钮统一走系统语义色。

### G. 语义区分色（特定模块专属，可自建）

MBTI 四大阵营用了四套「底色 + 墨色」成对令牌，说明**当模块需要差异化辨识时，可以自建一对 `-bg/-ink` 令牌**：

| 阵营 | 底色变量 | 浅色 | 墨色变量 | 浅色 |
| :--- | :--- | :--- | :--- | :--- |
| NT 理性 | `--fam-nt-bg` | `rgba(136,97,154,0.11)` | `--fam-nt-ink` | `#6B467C` |
| NF 理想 | `--fam-nf-bg` | `rgba(51,164,116,0.11)` | `--fam-nf-ink` | `#1F7A53` |
| SJ 守卫 | `--fam-sj-bg` | `rgba(66,152,180,0.11)` | `--fam-sj-ink` | `#256B82` |
| SP 探险 | `--fam-sp-bg` | `rgba(217,161,38,0.13)` | `--fam-sp-ink` | `#9E6F10` |

---

## 2.2 阴影（三层，深浅色策略不同）

| 变量 | 浅色 | 深色 |
| :--- | :--- | :--- |
| `--shadow-card` | `0 4px 24px rgba(0,0,0,0.04), 0 1px 2px rgba(0,0,0,0.03)` | `0 4px 24px rgba(0,0,0,0.36), 0 0 0 1px rgba(255,255,255,0.06)` |
| `--shadow-card-hover` | `0 12px 32px rgba(0,0,0,0.08), 0 2px 6px rgba(0,0,0,0.04)` | `0 12px 36px rgba(0,0,0,0.52), 0 0 0 1px rgba(255,255,255,0.14)` |
| `--shadow-tooltip` | `0 10px 30px rgba(0,0,0,0.12), 0 1px 3px rgba(0,0,0,0.06)` | `0 12px 32px rgba(0,0,0,0.60)` |

**关键技巧**：
- 浅色靠「弥散阴影」造浮起感。
- 深色（尤其 OLED 纯黑底）阴影几乎不可见，所以**叠加一层 `0 0 0 1px` 的白色描边**来勾勒卡片边界，这是深色模式卡片不至于「糊成一团」的关键。

---

## 2.3 圆角（同心圆角，外大内小）

| 变量 | 值 | 应用于 |
| :--- | :--- | :--- |
| `--radius-lg` | `24px` | 外层主卡片（`.card` / `.theater-card` / `.hero-scene-card`） |
| `--radius-md` | `18px` | 中层内嵌模块（`.bento-panel` / `.theater-canvas` / `.mbti-family-band` / `.option-card`） |
| `--radius-sm` | `14px` | 内层小部件（`.card-art-strip` / `.mbti-char-tile` / `.apple-input` / `.citation-box`） |
| `--radius-pill` | `9999px` | 胶囊与按钮（所有 `.btn` / `.badge` / `.dim-chip` / `.pill-stat`） |

> **同心圆角规则**：外层圆角必须 ≥ 内层圆角。若外层 24、内层也用 24，视觉上会「挤」；外层 24、内层 14~18 才有层次。详见 `03-typography-spacing.md`。

---

## 2.4 缓动曲线

| 变量 | 值 | 用途 |
| :--- | :--- | :--- |
| `--ease-apple` | `cubic-bezier(0.22, 1, 0.36, 1)` | 全部交互动效统一曲线（快启慢收、无过冲） |

---

## 2.5 完整可复制令牌

`docs/tokens.css` 已包含完整 `:root` 与 `[data-theme="dark"]` 两块。核心块如下：

```css
:root {
  --bg-canvas: #F5F5F7;         --bg-card: #FFFFFF;
  --bg-secondary: #F2F2F7;      --bg-tertiary: #E5E5EA;
  --bg-glass: rgba(245,245,247,0.78);
  --bg-tooltip: rgba(255,255,255,0.92);
  --border-hairline: rgba(0,0,0,0.06);
  --border-strong: rgba(0,0,0,0.13);

  --text-primary: #1D1D1F;      --text-secondary: #6E6E73;      --text-tertiary: #86868B;

  --sys-blue: #007AFF;  --sys-blue-soft: rgba(0,122,255,0.10);
  --sys-green: #34C759; --sys-green-soft: rgba(52,199,89,0.12);
  --sys-orange: #FF9500; --sys-orange-soft: rgba(255,149,0,0.12);
  --sys-red: #FF3B30;    --sys-red-soft: rgba(255,59,48,0.12);
  --sys-indigo: #5856D6; --sys-indigo-soft: rgba(88,86,214,0.12);

  --ink: #1D1D1F;       --paper-tint: #F7F6F2;   --paper-tint-2: #F0EFEA;
  --art-coral: #FF6B57; --art-sky: #2F80ED;      --art-amber: #F5B74F;
  --art-sage: #34C787;  --art-lilac: #9B7BF7;

  --shadow-card: 0 4px 24px rgba(0,0,0,0.04), 0 1px 2px rgba(0,0,0,0.03);
  --shadow-card-hover: 0 12px 32px rgba(0,0,0,0.08), 0 2px 6px rgba(0,0,0,0.04);
  --shadow-tooltip: 0 10px 30px rgba(0,0,0,0.12), 0 1px 3px rgba(0,0,0,0.06);

  --ease-apple: cubic-bezier(0.22, 1, 0.36, 1);
  --radius-lg: 24px; --radius-md: 18px; --radius-sm: 14px; --radius-pill: 9999px;
}
```

> **改主题三步**：① 在 `:root` 改浅色值；② 在 `[data-theme="dark"]` 改深色值；③ 需要时给新模块加一对专属令牌。完。
