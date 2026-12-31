# Editorial Paper UI — 暖纸编辑风 Skill

> 让 AI 助手为任意前端页面快速套上「暖纸编辑风」：一份精心排版的高级纸质评审文档质感。

![Editorial Paper UI 预览](img_1.png)

## 这是什么

`editorial-paper-ui` 是一个 **Agent Skill（技能）**，把一套精心打磨的「暖纸编辑风」设计系统固化下来，供 AI 编程助手在生成或改造 UI 时直接复用，从而保证风格统一、不用每次重新设计。

风格灵感来自 `judge-ai` 项目 `web/index.html`，一句话概括：

> 像一份精心排版的高级纸质评审文档：暖米纸底色 + 细噪点、衬线大标题带斜体强调、砖红点缀、墨色实心主按钮、细线小圆角卡片、克制而流畅的上浮入场。

### 核心视觉特征

| 维度 | 风格 |
|---|---|
| 背景 | 暖米纸色 `#f4efe6`，叠两个淡色光晕（砖红右上、墨绿左下）+ 全屏细噪点纹理 |
| 字体 | 标题用衬线 `Fraunces`，正文用 `Work Sans`，中文自动回落 PingFang / 雅黑 |
| 强调色 | 砖红 `#b5412f`（斜体关键词、focus 光圈、进行中状态） |
| 主按钮 | 墨色实底 `#1c1712` + 纸白字，hover 变砖红 |
| 卡片 | 亮纸面 + 1px 细边 + 柔和阴影，圆角仅 6px（克制） |
| 动效 | 统一 `rise` 上浮入场，逐区块 .08s / .16s 递增延迟 |

## 目录结构

```
editorial-paper-ui-skill/
├── editorial-paper-ui/          # Skill 本体
│   ├── SKILL.md                 # 技能定义与强制规则（给 AI 读）
│   ├── paper-ui.css             # 共享样式：令牌 + 背景 + 全部组件
│   └── reference.md             # 内联 fallback 完整 CSS + 组件速查
├── img_1.png                    # 风格预览图
├── LICENSE
└── readme.md
```

| 文件 | 用途 |
|---|---|
| `SKILL.md` | Skill 的元数据（`name` / `description`）与 15 条强制设计规则，AI 在生成 UI 时读取并遵守 |
| `paper-ui.css` | 可直接引用的共享样式表，包含设计令牌、纸面背景噪点、排版与全部通用组件 |
| `reference.md` | 无法引入外部 CSS 时的内联 fallback，以及单个组件的实现细节与配色速查表 |

## 安装

Skill 统一放在 CodeBuddy 的 skills 目录下：

```
C:\Users\<用户名>\.codebuddy\skills\
```

以本项目为例，目录结构应为：

```
C:\Users\<用户名>\.codebuddy\skills\
└── editorial-paper-ui\
    ├── SKILL.md
    ├── paper-ui.css
    └── reference.md
```

安装后即可在对话中通过自然语言触发（见下方「使用」）。

## 如何使用

### 方式一：让 AI 自动套用（推荐）

安装后，只要你在对话中提出相关需求，AI 就会自动识别并应用该风格。触发关键词包括：

- 「新建一个登录页 / 表单 / 仪表盘 / 表格页……」
- 「把当前页面改成**纸感风格 / 这种风格 / 之前的样式 / index.html 的样式**」

AI 会读取 `SKILL.md` 中的强制规则，并按 `paper-ui.css` 中的组件 class 生成页面。

### 方式二：手动引用样式文件（在普通项目里使用）

`paper-ui.css` 本身是一份零依赖的普通 CSS，可以脱离 Skill 独立使用：

1. 把 `editorial-paper-ui/paper-ui.css` 复制到你的项目静态目录（例如 `web/`）。
2. 在页面 `<head>` 中引入 Google Fonts 与样式文件：

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,500;9..144,600;9..144,700&family=Work+Sans:wght@400;500;600&display=swap" rel="stylesheet" />
<link rel="stylesheet" href="/web/paper-ui.css" />
```

3. 页面私有的样式写在自己的 `<style>` 里即可覆盖同名规则。

### 方式三：内联 fallback（单文件交付）

当无法引入外部文件时（如单文件 HTML 交付），把 `reference.md` 中的基础层 + 组件 CSS 内联进 `<style>`。

## 可用组件 class 速查

`paper-ui.css` 已内置以下通用组件，直接用对应 class 即可：

| 组件 | class |
|---|---|
| 页眉 / 品牌 | `.masthead`、`.brand`、`.brand-mark`、`.brand-name`、`.brand-sub`、`.endpoint` |
| 标题区 | `.intro`、`.eyebrow`（眉题）、`h1 em`（斜体强调）、`.lede` |
| 卡片 | `.card`（可叠加页面类做局部覆盖，如 `class="card uploader"`） |
| 表单 | `.field`、`.field label`、`.field input` |
| 按钮 | `.submit`（主）、`.refresh`（次）、`.delete-btn`（危险，`.confirm` 为确认态） |
| 拖拽上传 | `.dropzone`、`.dz-icon`、`.dz-title`、`.dz-hint`、`.dz-file`、`.drag`、`.has-file` |
| 进度条 | `.progress-row`、`.progress-state`、`.progress-pct`、`.progress-bar`（`.indeterminate` 不定态） |
| 结果提示块 | `.result` + `.ok` / `.err`，`.excerpt` |
| 表格 | `.table-wrap`、`.doc-name`、`.team-chip`、`.muted`、`.mono` |
| 空态 / 加载态 | `.empty`、`.lib-state` |

### 使用注意

- `.result` 不含显隐控制，页面需自行定义 `display:none` 与 `.show` 态。
- 交付前自查：纸色背景与噪点是否生效、字体是否加载、focus / hover / disabled / 成功 / 错误态是否齐全、移动端是否单列。

## 设计令牌（Design Tokens）

所有颜色、字体、阴影、圆角均通过 CSS 变量定义，改一处即可全局换肤：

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
  --ok: #3f6b4f;  --ok-bg: #eaf2ec;    /* 成功：墨绿 */
  --err: #b5412f; --err-bg: #f8e9e5;   /* 错误：同砖红系 */
  --shadow: 0 24px 60px -32px rgba(28, 23, 18, .45);
  --display: "Fraunces", Georgia, "Times New Roman", serif;
  --body: "Work Sans", "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif;
}
```

## 风格禁区

套用本风格时，AI 会主动避免以下做法：

- 纯白 `#fff` 背景、冷灰蓝默认色、紫渐变
- 大圆角（≥12px）、霓虹玻璃拟态
- 浏览器默认蓝色 focus 环（一律用砖红光圈）

## License

详见 [LICENSE](LICENSE)。
