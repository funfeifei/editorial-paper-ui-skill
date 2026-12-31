# Editorial Paper UI — 可复制基础 CSS 与组件库


> 首选方式：直接引用同目录的 `paper-ui.css`（judge-ai 内为 `/web/paper-ui.css`），已包含下方全部基础层与组件。
> 本文档仅用于：无法引入外部 CSS 时的内联 fallback，以及查阅单个组件的实现细节。

## 1. 字体引入（放在 `<head>`）

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,500;9..144,600;9..144,700&family=Work+Sans:wght@400;500;600&display=swap" rel="stylesheet" />
```

## 2. 基础层（每个页面必备）

```css
:root {
  --paper: #f4efe6;
  --paper-2: #ece3d2;
  --paper-3: #faf6ee;
  --ink: #1c1712;
  --ink-soft: #6b6155;
  --ink-faint: #9a8f80;
  --accent: #b5412f;
  --accent-deep: #8c2f1f;
  --line: #d9cdb6;
  --line-soft: #e7ddcb;
  --ok: #3f6b4f;
  --ok-bg: #eaf2ec;
  --err: #b5412f;
  --err-bg: #f8e9e5;
  --shadow: 0 24px 60px -32px rgba(28, 23, 18, .45);
  --display: "Fraunces", Georgia, "Times New Roman", serif;
  --body: "Work Sans", "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif;
}

* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: var(--body);
  color: var(--ink);
  background:
    radial-gradient(1200px 700px at 85% -10%, rgba(181, 65, 47, .08), transparent 60%),
    radial-gradient(900px 600px at -10% 110%, rgba(63, 107, 79, .07), transparent 55%),
    var(--paper);
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  -webkit-font-smoothing: antialiased;
}

/* 纸面噪点纹理 */
body::after {
  content: "";
  position: fixed;
  inset: 0;
  pointer-events: none;
  opacity: .35;
  mix-blend-mode: multiply;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='140' height='140'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.5'/%3E%3C/svg%3E");
}

main {
  flex: 1;
  width: 100%;
  max-width: 1120px;
  margin: 0 auto;
  padding: 44px 40px 64px;
}

/* 入场动画：区块按 .08s / .16s 递增延迟 */
@keyframes rise {
  from { opacity: 0; transform: translateY(16px); }
  to { opacity: 1; transform: translateY(0); }
}

/* 主题化滚动条 */
::-webkit-scrollbar { width: 10px; height: 10px; }
::-webkit-scrollbar-track { background: var(--paper-2); }
::-webkit-scrollbar-thumb { background: var(--line); border-radius: 99px; border: 2px solid var(--paper-2); }
::-webkit-scrollbar-thumb:hover { background: var(--ink-faint); }

@media (max-width: 760px) {
  main { padding: 34px 20px 44px; }
}
```

## 3. 页眉 / 品牌 / 页脚

```css
.masthead {
  max-width: 1120px; width: 100%; margin: 0 auto; padding: 28px 40px 0;
  display: flex; align-items: center; justify-content: space-between;
}
.brand { display: flex; align-items: center; gap: 14px; }
.brand-mark {
  width: 34px; height: 34px; border: 2px solid var(--ink); border-radius: 3px;
  display: grid; place-items: center; position: relative;
}
.brand-mark::after {
  content: ""; width: 14px; height: 2px; background: var(--accent);
  position: absolute; transform: rotate(-45deg);
}
.brand-name { font-family: var(--display); font-weight: 600; font-size: 19px; }
.brand-sub {
  display: block; font-family: var(--body); font-size: 11px; font-weight: 500;
  color: var(--ink-soft); letter-spacing: .14em; text-transform: uppercase; margin-top: 1px;
}
.endpoint { font-size: 12px; color: var(--ink-soft); display: flex; align-items: center; gap: 8px; }
.endpoint .dot {
  width: 8px; height: 8px; border-radius: 50%; background: var(--ok);
  box-shadow: 0 0 0 4px rgba(63, 107, 79, .15);
}
footer {
  width: 100%; max-width: 1120px; margin: 0 auto; padding: 0 40px 32px;
  font-size: 12px; color: var(--ink-faint);
  display: flex; justify-content: space-between; letter-spacing: .03em;
}
@media (max-width: 760px) {
  .masthead { padding: 22px 20px 0; }
  footer { padding: 0 20px 26px; flex-direction: column; gap: 8px; }
}
```

## 4. 标题区（Eyebrow + H1 + Lede）

```css
.intro { margin-bottom: 40px; animation: rise .5s cubic-bezier(.2,.8,.2,1) both; }
.eyebrow {
  font-size: 12px; font-weight: 600; letter-spacing: .22em; text-transform: uppercase;
  color: var(--accent); margin-bottom: 18px;
}
.eyebrow::before {
  content: ""; display: inline-block; width: 28px; height: 1px; background: var(--accent);
  vertical-align: middle; margin-right: 12px;
}
h1 {
  font-family: var(--display); font-weight: 600;
  font-size: clamp(36px, 4.6vw, 56px); line-height: 1.04; letter-spacing: -.015em;
  margin-bottom: 16px;
}
h1 em { font-style: italic; color: var(--accent); }
.lede { font-size: 16px; line-height: 1.7; color: var(--ink-soft); max-width: 60ch; }
```

```html
<section class="intro">
  <p class="eyebrow">Upload &amp; Library</p>
  <h1>把文档交给评审<em>助手</em></h1>
  <p class="lede">一句简短的说明文字，控制在两行以内。</p>
</section>
```

## 5. 卡片 / 表单 / 按钮

```css
.card {
  background: var(--paper-3); border: 1px solid var(--line); border-radius: 6px;
  box-shadow: var(--shadow); padding: 30px; margin-bottom: 44px;
  animation: rise .55s cubic-bezier(.2,.8,.2,1) both; animation-delay: .08s;
}
.field { display: flex; flex-direction: column; gap: 8px; }
.field label {
  font-size: 11px; font-weight: 600; letter-spacing: .1em; text-transform: uppercase; color: var(--ink-soft);
}
.field input {
  font-family: var(--body); font-size: 15px; color: var(--ink);
  padding: 12px 14px; background: var(--paper); border: 1px solid var(--line); border-radius: 4px;
  outline: none; transition: border-color .2s, box-shadow .2s;
}
.field input:focus { border-color: var(--accent); box-shadow: 0 0 0 3px rgba(181,65,47,.14); }
.field input::placeholder { color: var(--ink-faint); }

.submit {
  font-family: var(--display); font-size: 16px; font-weight: 600; letter-spacing: .02em;
  color: #faf6ee; background: var(--ink); border: none; border-radius: 4px; padding: 15px 20px;
  cursor: pointer; transition: background .2s, transform .1s;
}
.submit:hover:not(:disabled) { background: var(--accent); }
.submit:active:not(:disabled) { transform: translateY(1px); }
.submit:disabled { opacity: .55; cursor: not-allowed; }

/* 次级按钮 */
.refresh {
  font-family: var(--body); font-size: 13px; color: var(--ink-soft);
  background: none; border: 1px solid var(--line); border-radius: 4px; padding: 7px 14px;
  cursor: pointer; transition: border-color .2s, color .2s;
}
.refresh:hover { color: var(--ink); border-color: var(--ink-faint); }

/* 危险按钮：hover 显红，confirm 态整体填红 */
.delete-btn {
  font-family: var(--body); font-size: 13px; font-weight: 500;
  color: var(--accent); background: none; border: 1px solid var(--line); border-radius: 4px;
  padding: 6px 14px; cursor: pointer; transition: all .2s;
}
.delete-btn:hover { background: var(--err-bg); border-color: var(--err); }
.delete-btn.confirm { background: var(--err); border-color: var(--err); color: #fff; }
```

## 6. 表格 / Chip / 空态

```css
.table-wrap {
  background: var(--paper-3); border: 1px solid var(--line); border-radius: 6px;
  box-shadow: var(--shadow); overflow: hidden;
}
table { width: 100%; border-collapse: collapse; }
thead th {
  text-align: left; font-size: 11px; font-weight: 600; letter-spacing: .1em; text-transform: uppercase;
  color: var(--ink-soft); padding: 14px 20px; border-bottom: 1px solid var(--line);
}
tbody td { padding: 16px 20px; border-bottom: 1px solid var(--line-soft); font-size: 14px; vertical-align: middle; }
tbody tr:last-child td { border-bottom: none; }
tbody tr { transition: background .15s; }
tbody tr:hover { background: var(--paper-2); }
.doc-name { font-weight: 600; }
.team-chip {
  display: inline-block; font-size: 12px; color: var(--accent-deep);
  background: #f6e8e3; border: 1px solid #eccbc2; border-radius: 99px; padding: 2px 10px;
}
.muted { color: var(--ink-soft); }
.mono { font-variant-numeric: tabular-nums; }
.empty { padding: 56px 20px; text-align: center; color: var(--ink-soft); }
.empty p { font-size: 14px; }
.lib-state { padding: 26px 20px; text-align: center; color: var(--ink-faint); font-size: 14px; }
.lib-state.err { color: var(--err); }

@media (max-width: 760px) {
  thead th:nth-child(3), tbody td:nth-child(3) { display: none; } /* 按页面调整隐藏列 */
  thead th, tbody td { padding: 13px 14px; }
}
```

## 7. Dropzone（拖拽上传区）

```css
.dropzone {
  border: 1.5px dashed var(--line); border-radius: 4px; padding: 30px 20px;
  text-align: center; cursor: pointer; background: var(--paper);
  transition: border-color .2s, background .2s, transform .2s;
  display: flex; flex-direction: column; justify-content: center;
}
.dropzone:hover { border-color: var(--ink-faint); background: var(--paper-2); }
.dropzone.drag { border-color: var(--accent); background: #f6e8e3; transform: scale(1.01); }
.dropzone.has-file { border-style: solid; border-color: var(--ok); }
.dz-icon { width: 44px; height: 44px; margin: 0 auto 12px; color: var(--accent); }
.dz-title { font-family: var(--display); font-size: 18px; font-weight: 600; margin-bottom: 5px; }
.dz-hint { font-size: 13px; color: var(--ink-soft); }
```

## 8. 进度条 / 结果提示块

```css
.progress-row { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 10px; font-size: 13px; }
.progress-state { font-weight: 600; }
.progress-pct { color: var(--ink-soft); font-variant-numeric: tabular-nums; }
.progress-bar { height: 6px; background: var(--paper-2); border-radius: 99px; overflow: hidden; }
.progress-bar > span { display: block; height: 100%; width: 0; background: var(--accent); border-radius: 99px; transition: width .2s ease; }
.progress-bar.indeterminate > span { width: 40%; animation: slide 1.2s ease-in-out infinite; }
@keyframes slide { 0% { transform: translateX(-100%); } 100% { transform: translateX(350%); } }

.result { border-radius: 4px; padding: 18px; font-size: 14px; line-height: 1.65; animation: rise .4s ease both; }
.result.ok { background: var(--ok-bg); border: 1px solid #cfe0d4; }
.result.err { background: var(--err-bg); border: 1px solid #eccbc2; }
.result h3 { font-family: var(--display); font-size: 16px; font-weight: 600; margin-bottom: 6px; }
.result.ok h3 { color: var(--ok); }
.result.err h3 { color: var(--err); }
.result .excerpt {
  margin-top: 12px; padding-top: 12px; border-top: 1px solid rgba(28,23,18,.08);
  color: var(--ink-soft); font-size: 13px; max-height: 160px; overflow: auto; white-space: pre-wrap;
}
```

## 9. 常用配色速查

| 用途 | 值 |
|---|---|
| chip 底 / dropzone 拖入底 | `#f6e8e3` |
| chip 边 / 错误块边 | `#eccbc2` |
| 成功块边 | `#cfe0d4` |
| 主按钮文字 | `#faf6ee` |
| focus 光圈 | `rgba(181,65,47,.14)` |
| 状态点光晕（绿） | `rgba(63,107,79,.15)` |
| 内容分隔细线 | `rgba(28,23,18,.08)` |