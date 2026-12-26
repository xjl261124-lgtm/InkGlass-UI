# PROJECT_STATE — InkGlass UI 设计系统

> 最后更新：2026-12-26 | 当前状态：活跃 | 最近执行 Agent：Antigravity

## 1. 路径与仓库
- **工作区 / Git 根目录**：`E:\GPT projects\InkGlass-UI`
- **GitHub 仓库**：`https://github.com/xjl261124-lgtm/InkGlass-UI`
- **关联生产落地项目**：`Self Lab（自我观测实验室）`（`E:\antigravity\selflab`，线上：[self-lab.pages.dev](https://self-lab.pages.dev/)）
- **本地验证**：直接浏览器打开 `examples/self-lab.html`（零依赖离线可运行），或引用 `docs/tokens.css`

## 2. 目标与不可违背的铁律
- **核心定位**：零外部依赖、浅/深双态自适应、可直接套用于任何前端方向（工具产品、看板、个人站、交互实验）的「墨纸玻璃（Apple HIG Precision × Editorial Kinetic Paper）」前端设计系统。
- **五大设计铁律**：
  1. **界面极静，舞台极活**：顶栏与图标统一极简黑白几何线稿，色彩与纯 CSS/SVG 动态插画集中留给舞台与结果剧场卡。
  2. **叙事优先，拒绝冰冷堆表**：用专属角色图鉴与数据胶囊替代冗余 KPI 大盘与传统重图表。
  3. **零干扰专注心流**：进入主任务剥离多余导航，保持居中卡片舞台与严格的定时器/事件监听清理。
  4. **移动端一等公民**：吸顶毛玻璃栏、`3→2→1` Bento 响应式网格、大触控热区。
  5. **零外部依赖与匿名隐私**：全量内联 CSS Tokens、原生 JS、内联 SVG、`localStorage` 持久化；生产落地页脚不挂暴露个人仓库身份的外链。

## 3. 已完成进度与关键决定
- 完成 9 篇完整设计规范文档（`docs/01-philosophy.md` 至 `docs/09-quickstart.md`）与独立令牌样式表 `docs/tokens.css`（30+ 浅/深色变量 + 5 套编辑部点缀色 + 13 种纯 CSS 动效原语）。
- 完成 AI 协作技能卡（`skills/` 目录下 `SKILL.md`），支持任意 Agent 按规范一键套用生成页面。
- `examples/self-lab.html` 已同步演进至包含双人 PK / 伴侣恋爱地图、1333 题库、移动端双列紧凑布局与可选云鉴权解耦骨架的版本。

## 4. 已知问题与外部阻塞
- 注意 `README.md` 目录树中 `skills/` 子目录拼写与实际文件夹名保持一致核对即可，无功能性阻塞。

## 5. 下一步任务单
- [ ] 后续新建 Cloudflare Pages 纯静态子站或交互工具时，优先引用 `docs/tokens.css` 与 `docs/09-quickstart.md` 最小骨架。
- [ ] 若从 `Self Lab` 或新独立站沉淀出新的通用交互组件（如通用分享海报导出器、轻量弹窗原语），脱敏抽离回流至 `docs/05-components.md` 与 `docs/tokens.css`。
