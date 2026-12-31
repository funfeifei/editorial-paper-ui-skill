---
name: editorial-paper-ui
description: Applies the "Editorial Paper" warm-paper editorial UI style (cream paper background with grain texture, Fraunces serif display + Work Sans body, brick-red accent, ink buttons, hairline-border cards, subtle rise animations) to any frontend page. Use whenever creating or restyling UI, web pages, HTML prototypes, dashboards, forms, tables, login pages, or when the user asks for "这种风格 / 纸感风格 / 之前的样式 / index.html 的样式".
---

# Editorial Paper UI（暖纸编辑风）

用户指定的默认 UI 风格，提炼自 judge-ai 项目 `web/index.html`。所有新页面、新组件默认采用本风格，除非用户明确要求其他风格。

## 风格一句话

像一份精心排版的高级纸质评审文档：暖米纸底色 + 细噪点、衬线大标题带斜体强调、砖红点缀、墨色实心主按钮、细线小圆角卡片、克制而流畅的上浮入场。

## 核心设计令牌（必须原样使用）

```css
:root {
  --paper: #f4efe6;      /* 页面底色：暖米纸 */
  --paper-2: #ece3d2;    /* hover / 次级面 */
  --paper-3: #faf6ee;    /* 卡片面（比底色更亮） */
  --ink: #1c1712;        /* 主文字 / 主按钮底 */
  --ink-soft: #6b6155;   /* 次级文字 */
  --ink-faint: #9a8f80;  /* 弱化文字 / placeholder */
  --accent: #b5412f;     /* 砖红：强调、focus、进行中 */
  --accent-deep: #8c2f1f;
  --line: #d9cdb6;       /* 边框 */
  --line-soft: #e7ddcb;  /* 表格行分隔线 */
  --ok: #3f6b4f;   --ok-bg: #eaf2ec;    /* 成功：墨绿 */
  --err: #b5412f;  --err-bg: #f8e9e5;   /* 错误：同砖红系 */
  --shadow: 0 24px 60px -32px rgba(28, 23, 18, .45);
  --display: "Fraunces", Georgia, "Times New Roman", serif;
  --body: "Work Sans", "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif;
}
```

字体引入（Google Fonts）：
`Fraunces:opsz,wght@9..144,400;9..144,500;9..144,600;9..144,700` + `Work Sans:wght@400;500;600`，并加 `preconnect`。

## 强制规则

1. **背景**：`--paper` 上叠两个大 radial-gradient 光晕（砖红 rgba(181,65,47,.08) 在右上、墨绿 rgba(63,107,79,.07) 在左下），再用 `body::after` 铺 fixed 全屏 SVG fractalNoise 噪点（opacity .35，mix-blend-mode: multiply，pointer-events: none）。
2. **字体分工**：标题、卡片标题、主按钮、品牌名用 `--display`（Fraunces, weight 600）；正文、表单、表格、标签用 `--body`。中文自动回落 PingFang/雅黑。
3. **大标题**：`font-size: clamp(36px, 4.6vw, 56px); line-height: 1.04; letter-spacing: -.015em`；关键词用 `<em>` 斜体 + `--accent` 上色。
4. **Eyebrow 眉题**：h1 上方一行 12px / 600 / 大写 / letter-spacing .22em 的砖红小字，`::before` 带 28px 长横线。
5. **小标签**：表单 label、表头统一 11px / 600 / 大写 / letter-spacing .1em / `--ink-soft`。
6. **圆角克制**：卡片 6px，内部元素（按钮/输入框/提示块）4px，chip 和进度条 99px。绝不用大圆角。
7. **卡片**：`--paper-3` 面 + 1px `--line` 边 + `--shadow`，内边距 30px。
8. **主按钮**：墨色实底（`--ink`）+ 纸白字（#faf6ee），Fraunces 600；hover 变 `--accent`，active 下沉 1px，disabled opacity .55。次按钮为透明底 + `--line` 细边。
9. **输入框**：`--paper` 底 + `--line` 边；focus 时边变 `--accent` 并加 `0 0 0 3px rgba(181,65,47,.14)` 光圈。
10. **状态色**：成功用墨绿 `--ok`，错误用砖红 `--err`，提示块用对应 `-bg` 浅底 + 同系细边。状态点带同色 15% 透明外圈光晕。
11. **动效**：入场统一 `rise`（opacity 0→1，translateY 16px→0，.5s cubic-bezier(.2,.8,.2,1) both），各区块按 .08s / .16s 逐级延迟；交互过渡 .15–.2s。不做花哨动画。
12. **布局**：内容居中 `max-width: 1120px`，桌面左右 padding 40px；页眉为品牌标（34px 方框 + 砖红斜线）+ 右侧状态/链接；页脚 12px `--ink-faint` 两端对齐。
13. **表格**：无竖线，表头小标签样式 + `--line` 底线，行分隔 `--line-soft`，行 hover `--paper-2`，数字用 `font-variant-numeric: tabular-nums`。
14. **响应式**：≤760px 时 padding 收为 20px、多列 grid 变单列、表格隐藏次要列。
15. **滚动条**：如需自定义，用本调色板（track `--paper-2`，thumb `--line`，hover `--ink-faint`），细窄款式。

## 禁止事项

- 禁止纯白 #fff 背景、冷灰蓝默认色、紫渐变、大圆角（≥12px）、霓虹玻璃拟态。
- 禁止默认浏览器蓝 focus 环，一律用砖红光圈。
- 危险操作按钮 hover 才显红底，二次确认时整体填充 `--err`（参考删除按钮 confirm 态）。

## 使用方式

新建或改造任何 UI 时，优先复用共享样式文件 [paper-ui.css](paper-ui.css)（已包含令牌 + 背景噪点 + 排版 + 全部通用组件）：

1. **judge-ai 项目内**：文件已位于 `web/paper-ui.css`，页面 `<head>` 直接加 `<link rel="stylesheet" href="/web/paper-ui.css" />`（字体 link 照常保留），页面私有样式写在自己的 `<style>` 里即可覆盖同名规则。参考已迁移的 `web/index.html`。
2. **其他项目**：把本 skill 目录下的 `paper-ui.css` 复制到项目静态目录，再用相对路径引用。
3. 仅当无法引入外部文件（如单文件交付）时，才按 [reference.md](reference.md) 内联完整基础 CSS。
4. 按上方强制规则逐条对照；组件细节（dropzone、进度条、结果块、chip、空态）均已内置于 paper-ui.css，直接用对应 class 即可。
5. 交付前自查：纸色背景与噪点是否生效、字体是否加载、focus/hover/disabled/成功/错误态是否齐全、移动端是否单列。

注意：共享文件中 `.result` 不含显隐控制，页面需自行定义 `display:none` 与 `.show` 态；卡片用 `.card` 类，可叠加页面类（如 `class="card uploader"`）做局部覆盖。