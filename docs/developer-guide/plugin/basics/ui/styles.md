---
title: 样式与 CSS 层
description: 把插件样式输出到 halo-plugins 层获得隔离，配置 Tailwind CSS v4 或 UnoCSS，避免覆盖 Console 与用户中心的主题变量和响应式样式
---

Halo 2.28.0 起，Console 和用户中心的 `<head>` 第一个样式块固定声明完整的层序：

```css
@layer properties, theme, base, halo-plugins, components, utilities;
```

插件样式由 Halo 插入到这条声明之后、宿主样式之前，所以插件的层不会注册到宿主层之前。层序决定优先级：跨层比较时不看选择器特异性，只有 `!important` 能反转结果。`halo-plugins` 位于 `base` 之后、`components` 与 `utilities` 之前，即插件高于宿主的基础重置，低于宿主的组件和原子类。

未把样式输出到层的插件保持原有行为：它的规则没有分层，优先级高于所有层，可以覆盖宿主的 `.hidden` 之类原子类。这类插件升级时按本页调整一次即可。

## 使用插件层 {#plugin-layer}

插件样式要落在 `halo-plugins.<pluginId>`，也可以是它的子层。`<pluginId>` 是 `plugin.yaml` 中 `metadata.name` 的值，例如 `halo-plugins.plugin-hello-world`。

需要遵守以下规则：

1. 只使用 `halo-plugins` 这个层名（含子层）。自创的顶层层名会被追加到层序末尾，排在 `utilities` 之后，等于绕过隔离。
2. 不要输出 `:root`、`html`、`body`、`*` 选择器，也不要定义宿主的主题变量：`--ui-*`、`--spacing`、`--font-*`、`--default-*`、`--color-*`、`--text-*`、`--radius-*`、`--shadow-*`。
3. 未分层的规则优先级高于所有层，插件自己写的 CSS 也要显式包进层里。
4. `@property`、`@keyframes`、`@font-face` 这类全局 at-rule 不受层保护，名称要带插件前缀，例如 `@property --<pluginId>-*`、`@keyframes <pluginId>-*` 和带前缀的字体 family。它们和宿主同名时会互相覆盖：Tailwind 会注册全局的 `--tw-*`，UnoCSS 会注册 `--un-*`。

与宿主同名的原子类（`hidden`、`text-sm`、`p-4` 等）始终由宿主生效，这是层序的设计目标。插件确实需要覆盖宿主时，再用 Tailwind 的 `!` 或 UnoCSS 的 `!` 前缀，并且只覆盖自己界面里的元素。

## Tailwind CSS v4 {#tailwind}

推荐把样式表的入口写成：

```css title="src/style.css"
@reference "tailwindcss";
@import "tailwindcss/utilities.css" layer(halo-plugins.<pluginId>.utilities);
@source "./**/*.{vue,ts,tsx}";
@import "@halo-dev/design-tokens/tailwind.css";

/* 可选：插件自己的设计变量，inline 会把值内联进 utilities，不输出 CSS 变量 */
@theme inline {
  --color-my-plugin-brand: #ff0000;
}
```

- `@reference` 只在编译期为 `@apply` 和 `@theme` 提供 Tailwind 的主题与 utilities 定义，不输出 CSS，因此不会输出默认主题变量和 preflight。
- `tailwindcss/utilities.css` 只产出用到的原子类，并显式放进 `halo-plugins.<pluginId>` 的子层。
- 生成的 utilities 自带 fallback，例如 `var(--spacing, 0.25rem)`：宿主定义了同名变量就跟随宿主，没有定义也能工作。
- `@halo-dev/design-tokens/tailwind.css` 只提供映射，`bg-primary`、`text-foreground`、`rounded-base`、`dark:*` 等语义类引用 `var(--ui-*)`，产物里既没有 `:root` 块，也没有任何 `--ui-*` 定义。

以下写法会破坏宿主样式：

| 写法                                                                   | 后果                                                                                      |
| ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `@import "tailwindcss" layer(halo-plugins.<pluginId>)`                 | 默认主题进入插件层并高于宿主 `theme`，宿主的 `--default-font-family` 被覆盖，页面字体被改 |
| `@import "tailwindcss"`                                                | 产物落在宿主同名层；插件样式晚于宿主加载时会覆盖宿主主题变量                              |
| `@import "tailwindcss/theme.css" layer(halo-plugins.<pluginId>.theme)` | 同上，主题变量进入插件层并覆盖宿主                                                        |
| 不加 `@reference` 的 `@theme { … }`                                    | 变量定义输出在层外，优先级最高                                                            |

插件需要运行时可覆盖的主题变量时，变量名带插件前缀并手写定义：

```css
@layer halo-plugins.<pluginId>.theme {
  :root,
  :host {
    --my-plugin-brand: #ff0000;
  }
}
```

把 `@theme` 写在 `@layer` 块内部时 Tailwind 不会输出变量定义，不要这样写。

## UnoCSS {#unocss}

```ts title="uno.config.ts"
import { defineConfig, presetWind4 } from "unocss";

export default defineConfig({
  presets: [presetWind4({ preflights: { reset: false } })],
  outputToCssLayers: {
    cssLayerName: (layer) => `halo-plugins.<pluginId>.${layer}`,
  },
});
```

- 必须开启 `outputToCssLayers`，并把所有层名映射到 `halo-plugins.<pluginId>.*`。默认产物不分层，插件的 `.hidden` 会直接覆盖宿主的 `hidden lg:flex`。
- 关闭 reset（`preflights: { reset: false }`）。开启 preflights 会把 `--font-sans`、`--default-font-family`、`--spacing` 写进插件层，高于宿主 `theme`，宿主的字体和间距被改。
- UnoCSS 的主题变量名与宿主使用的 Tailwind v4 不一致。UnoCSS 使用 `--text-sm-fontSize`、`--text-sm-lineHeight`，宿主使用 `--text-sm`、`--text-sm--line-height`。宿主没有 UnoCSS 的变量名，依赖主题的 utilities 会静默失效，例如 `text-3xl` 保持 16px 而不是 30px。

处理变量名有两条路线。

**使用官方 preset。** `@halo-dev/design-tokens` 提供 UnoCSS preset，自带 UnoCSS 需要的变量定义：

```ts title="uno.config.ts"
import { defineConfig, presetWind4 } from "unocss";
import presetHaloDesignTokens from "@halo-dev/design-tokens/unocss";

export default defineConfig({
  outputToCssLayers: {
    cssLayerName: (layer) =>
      layer === "default" ? "halo-plugins" : `halo-plugins.${layer}`,
  },
  presets: [
    presetWind4({
      dark: { dark: '[data-theme="dark"]' },
      preflights: { reset: false },
    }),
    presetHaloDesignTokens({ preset: "wind4" }),
  ],
});
```

代价是 preset 会把 `--spacing`、`--radius-*`、`--font-*` 这些与宿主同名的变量写进插件层，宿主自定义它们时会被插件覆盖，例如宿主设置 `--spacing: 0.5rem` 后 `p-4` 从 32px 变成 16px。

**手写映射。** 只定义 UnoCSS 专用的变量名并指向宿主变量，完全不碰宿主同名变量：

```css
@layer halo-plugins.<pluginId>.theme {
  :root,
  :host {
    --text-3xl-fontSize: var(--text-3xl, 1.875rem);
    --text-3xl-lineHeight: var(--text-3xl--line-height, calc(2.25 / 1.875));
  }
}
```

这样宿主自定义 `--spacing` 时不受影响，代价是要自己维护用到的变量清单。

## 插件自己写的 CSS {#custom-css}

```css
@layer halo-plugins.<pluginId> {
  .my-plugin-card {
    /* … */
  }
}
```

Vue 单文件组件的 `<style scoped>` 规则默认未分层，同样要包进层里，scoped 的属性选择器不影响层序。在 `<style>` 中使用 `@apply` 时，需要先写 `@reference "tailwindcss";`。

`@import` 必须出现在样式表最前面（`@charset` 与 `@layer` 语句之后），写在层块内部的 `@import` 会被浏览器整份忽略。产物里如果还有 `@import`，要提到最前面并写成 `@import url("…") layer(halo-plugins.<pluginId>);`。

## 构建后自检 {#checklist}

对产物（例如 `dist/style.css`）确认：

- 所有 `@layer` 名称都以 `halo-plugins` 开头。
- 层外没有规则块，`@property`、`@keyframes`、`@font-face` 除外。
- 没有 `:root`、`html`、`body`、`*` 选择器。
- 没有定义 `--ui-*`、`--spacing`、`--font-*`、`--default-*`、`--color-*`、`--text-*`、`--radius-*`、`--shadow-*`。
- `@property`、`@keyframes`、`@font-face` 的名称都带插件前缀，没有 `--tw-*`、`--un-*` 这类与宿主共用的全局名称。
- `@import`（如果有）在最前面并且带 `layer()`。

```bash
rg -n '@layer' dist/style.css
rg -n ':root|^html|^body|^\*' dist/style.css
rg -n '@property|@keyframes|@font-face' dist/style.css
```
