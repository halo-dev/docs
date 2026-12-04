---
title: 内容样式
description: 从 Halo 2.28.0 起使用 @halo-dev/content-css 在主题、评论组件和插件中渲染富文本，统一 .halo-content 样式契约、紧凑排版、暗色模式和可覆盖的设计变量
---

主题、评论组件和插件都会把 Halo 保存的富文本 HTML 渲染到页面上。从 Halo 2.28.0 开始，这些场景可以统一使用 `@halo-dev/content-css`：一个只包含 CSS 的包，把标题、列表、表格、代码块、媒体等内容的排版收敛到 `.halo-content` 这一个类名上，避免各处重复引入 `github-markdown-css` 或各自维护一套样式。

## 安装与引入

```bash
pnpm add @halo-dev/content-css
```

```css title="src/css/content.css"
@import "@halo-dev/content-css/content.css";

/* 在 Console 和用户中心中，追加 Halo UI 预设，详见后文 */
```

给承载富文本的元素添加 `halo-content` 类即可：

```html
<div class="halo-content" th:utext="${post.content.content}"></div>
```

:::warning
这个包不包含 HTML 净化。渲染不可信内容时，需要由集成方先做 XSS 过滤。
:::

如果宿主项目使用 Tailwind CSS，请在该包之后再引入，使 `components` 层级排在 `utilities` 之前，这样工具类可以直接覆盖内容默认样式，而不需要 `!important`。

## 紧凑排版

评论、通知、快照等场景通常需要更紧凑的间距，在基础类旁加 `halo-content-sm` 即可：

```html
<div class="halo-content halo-content-sm">...</div>
```

这个变体只调整间距、字号和圆角，不会改变 HTML 结构，也不会改变主题可覆盖的变量名。

## 暗色模式

`content.css` 自带一套默认的暗色变量，当内容元素或它的任意祖先带有 `data-theme="dark"` 或 `dark` 类时生效：

```html
<div data-theme="dark">
  <article class="halo-content">...</article>
</div>
```

页面背景和正文颜色仍由宿主决定，默认暗色变量只调整链接、边框、表面色和次要文字。主题需要自己的配色时，可以按下一节的方式覆盖变量。

## 设计变量

内容样式通过一组 `--halo-content-*` 变量描述外观，默认值保持中性：正文和标题颜色继承宿主，边框、表面色和次要文字使用与主题无关的灰色。主题可以把这些变量映射到自己的设计变量上，使内容与站点风格一致：

```css
@import "@halo-dev/content-css/content.css";

.halo-content {
  --halo-content-font-sans: var(--theme-font-body);
  --halo-content-text: var(--theme-text);
  --halo-content-heading: var(--theme-heading);
  --halo-content-link: var(--theme-accent);
  --halo-content-border: var(--theme-border);
}
```

常用的变量如下：

| 变量                             | 作用               |
| -------------------------------- | ------------------ |
| `--halo-content-font-sans`       | 正文字体           |
| `--halo-content-font-mono`       | 代码和键盘按键字体 |
| `--halo-content-font-size`       | 基础字号           |
| `--halo-content-line-height`     | 基础行高           |
| `--halo-content-text`            | 正文颜色           |
| `--halo-content-heading`         | 标题颜色           |
| `--halo-content-muted`           | 次要文字颜色       |
| `--halo-content-link`            | 链接颜色           |
| `--halo-content-border`          | 边框和分隔线       |
| `--halo-content-surface`         | 表头和浅色表面     |
| `--halo-content-code-bg`         | 行内代码背景       |
| `--halo-content-code-block-bg`   | 代码块背景         |
| `--halo-content-code-block-text` | 代码块文字颜色     |
| `--halo-content-radius`          | 内容块圆角         |
| `--halo-content-paragraph-gap`   | 段落间距           |
| `--halo-content-heading-gap`     | 标题上方的间距     |
| `--halo-content-block-gap`       | 块级元素之后的空间 |

完整的变量契约（包括高亮标记、焦点环、选区、表格单元格内边距等）以源码中的 `src/tokens.css` 为准，默认暗色覆盖在 `src/tokens-dark.css`。

## 在 Console 和用户中心使用

Console 和用户中心使用 Halo 自己的设计变量。引入包提供的预设，可以把内容变量映射到 `--ui-*`，让内容自动跟随控制台的亮色、暗色主题：

```ts
import "@halo-dev/content-css/content.css";
import "@halo-dev/content-css/presets/halo-ui.css";
```

预设必须在 `content.css` 之后引入，否则映射不会生效。插件在 Console 或用户中心渲染文章摘要、通知正文等内容时，应优先使用这一组合，而不是另外实现一套排版。

## 覆盖范围

`content.css` 覆盖 Markdown 排版以及 Halo 编辑器产出的内容节点，包括：

- 标题、段落、列表、任务列表、引用和分隔线
- 链接、强调、高亮、键盘按键和脚注
- 表格，包括超出宽度时自动横向滚动，以及编辑器产出的 `.halo-table-wrapper`
- 行内代码、代码块，以及块级的音频、视频、iframe 和图片，包含 `figure` 内的媒体
- `details` 折叠块、`gallery` 图库和 `columns` 分栏

## 从 `.markdown-body` 迁移

`.markdown-body` 作为兼容别名保留到下一个大版本，方便已有集成先完成升级。新代码应直接使用 `halo-content`。迁移时请移除 `github-markdown-css`，同一个元素上同时加载两套样式会产生冲突规则。

## 限制

这个版本有意不覆盖编辑器为图库、分栏和表格保存的内联布局样式，这些块会保持编辑器中的布局。语义化的块级类名和更完整的主题控制计划在后续版本提供。
