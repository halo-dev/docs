---
title: 样式与设计变量
description: 编写插件界面样式：把样式输出到 halo-plugins 层与宿主隔离，接入 Tailwind CSS v4 或 UnoCSS，并使用 @halo-dev/design-tokens 的语义化变量、控件尺寸和主题
---

从 Halo 2.28.0 开始，Console 和用户中心固定声明 CSS 层序，并为插件样式保留 `halo-plugins` 层；同时 Console、用户中心、编辑器和插件共用 `@halo-dev/design-tokens` 提供的一套设计变量。插件在构建时只引用变量名，取值由宿主在运行时注入，因此宿主切换外观或主题后，插件不需要重新构建。

## 宿主层序与插件层 {#plugin-layer}

Halo 2.28.0 起，Console 和用户中心的 `<head>` 第一个样式块固定声明完整的层序：

```css
@layer properties, theme, base, halo-plugins, components, utilities;
```

插件样式由 Halo 插入到这条声明之后、宿主样式之前，所以插件的层不会注册到宿主层之前。层序决定优先级：跨层比较时不看选择器特异性，只有 `!important` 能反转结果。`halo-plugins` 位于 `base` 之后、`components` 与 `utilities` 之前，即插件高于宿主的基础重置，低于宿主的组件和原子类。

未把样式输出到层的插件保持原有行为：它的规则没有分层，优先级高于所有层，可以覆盖宿主的 `.hidden` 之类原子类。这类插件升级时按本页调整一次即可。

插件样式要落在 `halo-plugins.<pluginId>`，也可以是它的子层。`<pluginId>` 是 `plugin.yaml` 中 `metadata.name` 的值，例如 `halo-plugins.plugin-hello-world`。

需要遵守以下规则：

1. 只使用 `halo-plugins` 这个层名（含子层）。自创的顶层层名会被追加到层序末尾，排在 `utilities` 之后，等于绕过隔离。
2. 不要定义宿主的主题变量：`--ui-*`、`--spacing`、`--font-*`、`--default-*`、`--color-*`、`--text-*`、`--radius-*`、`--shadow-*`，也不要用 `:root`、`html`、`body`、`*` 写改变宿主的全局规则。插件自己的变量（带插件前缀）和 UnoCSS 需要的专用别名不在此限。
3. 未分层的规则优先级高于所有层，插件自己写的 CSS 也要显式包进层里。
4. `@property`、`@keyframes`、`@font-face` 这类全局 at-rule 不受层保护，名称要带插件前缀，例如 `@property --<pluginId>-*`、`@keyframes <pluginId>-*` 和带前缀的字体 family。它们和宿主同名时会互相覆盖：Tailwind 会注册全局的 `--tw-*`，UnoCSS 会注册 `--un-*`。

与宿主同名的原子类（`hidden`、`text-sm`、`p-4` 等）始终由宿主生效，这是层序的设计目标。插件确实需要覆盖宿主时，再用 Tailwind 的 `!` 或 UnoCSS 的 `!` 前缀，并且只覆盖自己界面里的元素。

## 接入 Tailwind CSS v4 {#tailwind}

插件使用 Tailwind CSS v4 时，需要安装 `tailwindcss` 和设计变量包，并按所用构建工具启用 Tailwind（Vite 使用 `@tailwindcss/vite`，Rsbuild 使用 `@tailwindcss/postcss`）：

```bash
pnpm add -D tailwindcss @halo-dev/design-tokens@2.28.0
```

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

## 接入 UnoCSS {#unocss}

```ts title="uno.config.ts"
import { defineConfig, presetWind4 } from "unocss";

export default defineConfig({
  presets: [
    presetWind4({
      variablePrefix: "<pluginId>-",
      preflights: { reset: false },
    }),
  ],
  outputToCssLayers: {
    cssLayerName: (layer) =>
      layer === "default"
        ? "halo-plugins.<pluginId>"
        : `halo-plugins.<pluginId>.${layer}`,
  },
});
```

- 必须开启 `outputToCssLayers`，并把 `default` 和所有子层映射到 `halo-plugins.<pluginId>` / `halo-plugins.<pluginId>.*`。默认产物不分层，插件的 `.hidden` 会直接覆盖宿主的 `hidden lg:flex`。
- 设置 `variablePrefix`（例如 `<pluginId>-`），让 UnoCSS 生成的内部变量和 `@property` 带上插件前缀，避免多个插件之间共用全局名称。
- 关闭 reset（`preflights: { reset: false }`）。开启 preflights 会把 `--font-sans`、`--default-font-family`、`--spacing` 写进插件层，高于宿主 `theme`，宿主的字体和间距被改。
- Halo 以 `data-theme` 标记主题，不使用 `.dark` 类，需要把 `dark` 变体指向 `[data-theme="dark"]`，否则 `dark:` 会生成永远不会匹配的 `.dark` 选择器。
- UnoCSS 的主题变量名与宿主使用的 Tailwind v4 不一致。UnoCSS 使用 `--text-sm-fontSize`、`--text-sm-lineHeight`，宿主使用 `--text-sm`、`--text-sm--line-height`。宿主没有 UnoCSS 的变量名，依赖主题的 utilities 会静默失效，例如 `text-3xl` 保持 16px 而不是 30px。
- `@halo-dev/design-tokens` 提供 UnoCSS preset，让插件直接使用与 Tailwind 同名的语义工具类和控件尺寸，例如 `bg-surface`、`rounded-base`、`h-control-md`。默认映射面向 `presetWind3`；使用 `presetWind4` 时传入 `{ preset: "wind4" }` 切换到 Wind4 的主题键映射，两种映射生成相同的工具类名称。

处理变量名有两条路线。

**使用官方 preset。** 自带 UnoCSS 需要的变量定义：

```ts title="uno.config.ts"
import { defineConfig, presetWind4 } from "unocss";
import presetHaloDesignTokens from "@halo-dev/design-tokens/unocss";

export default defineConfig({
  outputToCssLayers: {
    cssLayerName: (layer) =>
      layer === "default"
        ? "halo-plugins.<pluginId>"
        : `halo-plugins.<pluginId>.${layer}`,
  },
  presets: [
    presetWind4({
      variablePrefix: "<pluginId>-",
      dark: { dark: '[data-theme="dark"]' },
      preflights: { reset: false },
    }),
    presetHaloDesignTokens({ preset: "wind4" }),
  ],
});
```

`presetWind4` 默认的 `preflights.theme` 和 `presetHaloDesignTokens({ preset: "wind4" })` 自带的 preflight 会把 UnoCSS 需要的变量（如 `--text-3xl-fontSize`、`--spacing-control-md`）写进插件层，让 `text-3xl`、`h-control-md` 等工具类可以直接使用。代价是它们也会把 `--spacing`、`--radius-*`、`--font-*` 这些与宿主同名的变量写进插件层，宿主自定义这些变量时会被插件覆盖，例如宿主设置 `--spacing: 0.5rem` 后 `p-4` 从 32px 变成 16px。

如果不接受覆盖宿主同名变量，可以关闭 `preflights.theme` 并清空 design-tokens preset 的 `preflights`，再按下方“手写映射”在插件根容器内补充用到的 UnoCSS 变量：

```ts title="uno.config.ts"
import { defineConfig, presetWind4 } from "unocss";
import presetHaloDesignTokens from "@halo-dev/design-tokens/unocss";

const haloDesignTokens = {
  ...presetHaloDesignTokens({ preset: "wind4" }),
  preflights: [],
};

export default defineConfig({
  outputToCssLayers: {
    cssLayerName: (layer) =>
      layer === "default"
        ? "halo-plugins.<pluginId>"
        : `halo-plugins.<pluginId>.${layer}`,
  },
  presets: [
    presetWind4({
      variablePrefix: "<pluginId>-",
      dark: { dark: '[data-theme="dark"]' },
      preflights: { reset: false, theme: false },
    }),
    haloDesignTokens,
  ],
});
```

使用 `presetWind3` 时不需要 `preset` 参数，它只生成工具类，不会声明这些变量：

```ts title="uno.config.ts"
import { defineConfig, presetWind3 } from "unocss";
import presetHaloDesignTokens from "@halo-dev/design-tokens/unocss";

export default defineConfig({
  outputToCssLayers: {
    cssLayerName: (layer) =>
      layer === "default"
        ? "halo-plugins.<pluginId>"
        : `halo-plugins.<pluginId>.${layer}`,
  },
  presets: [
    presetWind3({
      variablePrefix: "<pluginId>-",
      dark: { dark: '[data-theme="dark"]' },
      preflights: { reset: false },
    }),
    presetHaloDesignTokens(),
  ],
});
```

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

## 设计变量 {#design-tokens}

设计变量由 `@halo-dev/design-tokens` 提供，安装与 Halo 版本一致的包：

```bash
pnpm add -D @halo-dev/design-tokens@2.28.0
```

宿主已经声明了全部变量，插件的样式入口只需要引入 Tailwind 映射（Tailwind 入口见上一节）：

```css
@import "@halo-dev/design-tokens/tailwind.css";
```

不要再引入 `@halo-dev/design-tokens/tokens.css` 或 `base.css`。前者是宿主声明变量值的地方，后者是宿主的全局基础样式，重复引入会让插件页面脱离宿主主题。只有在 Storybook、独立预览页面等脱离宿主的场景才需要把三个文件一起引入。

使用 UnoCSS 时通过官方的 preset 获得同一套工具类，不需要再引入 CSS 文件。

### 语义化工具类

优先使用语义化名称，不要写具体的颜色值或灰阶。常用的工具类与变量如下：

| 用途                   | 工具类                      | CSS 变量                          |
| ---------------------- | --------------------------- | --------------------------------- |
| 页面背景               | `bg-background`             | `--ui-color-background`           |
| 卡片、输入框等表面     | `bg-surface`                | `--ui-color-surface`              |
| 静态次级表面、表头     | `bg-surface-subtle`         | `--ui-color-surface-subtle`       |
| 静态弱化层、分段轨道   | `bg-surface-muted`          | `--ui-color-surface-muted`        |
| 弹窗、下拉等浮层       | `bg-surface-elevated`       | `--ui-color-surface-elevated`     |
| 正文                   | `text-foreground`           | `--ui-color-foreground`           |
| 次要文字               | `text-foreground-secondary` | `--ui-color-foreground-secondary` |
| 辅助说明               | `text-foreground-muted`     | `--ui-color-foreground-muted`     |
| 图标、装饰、禁用文字   | `text-foreground-subtle`    | `--ui-color-foreground-subtle`    |
| 分隔线                 | `border-border`             | `--ui-color-border`               |
| 输入框、按钮等控件边框 | `border-input`              | `--ui-color-input`                |
| 键盘焦点环             | `ring-ring`                 | `--ui-color-ring`                 |

语义色有 `primary`、`neutral`、`danger`、`success`、`warning`、`info` 六种，每种都提供实心底色、前景色和浅色变体：

| 后缀               | 用途                         | 示例                                    |
| ------------------ | ---------------------------- | --------------------------------------- |
| 无后缀             | 实心背景                     | `bg-primary`                            |
| `foreground`       | 实心背景上的文字和图标       | `text-primary-foreground`               |
| `soft`             | 可叠加在任意表面上的浅色背景 | `bg-primary-soft`                       |
| `strong`           | 浅色背景上的文字、链接和图标 | `text-primary-strong`                   |
| `hover` / `active` | 悬停和按下状态               | `bg-primary-hover`、`bg-primary-active` |

实心组件必须显式配对前景色，例如 `bg-primary text-primary-foreground`；浅色背景上的彩色文字使用 `*-strong`，不要使用低对比度的 `*-500` 灰阶。`*-strong` 和链接色由对应语义色在 OKLCH 空间内限制亮度得出，保留原有的色相和彩度：浅色外观的亮度上限为 `0.58`，深色外观的亮度下限为 `0.76`。因此覆盖 `--ui-color-primary` 时，`text-primary-strong` 和链接颜色会按同一规则重新计算。卡片和按钮的圆角统一使用 `rounded-base` 或由其派生的 `rounded-*`，不要写死像素值。

```html
<div class="rounded-base border-border bg-surface text-foreground border p-4">
  <h3 class="text-sm font-medium">插件设置</h3>
  <p class="text-foreground-muted mt-1 text-xs">保存后立即生效。</p>
  <button
    class="bg-primary text-primary-foreground mt-3 h-control-md px-control-x-md text-control-md rounded-base"
  >
    保存
  </button>
</div>
```

### 交互状态

从 2.28.0 开始，中性表面的悬停、选中和按下由同一层半透明覆盖色从当前表面自动派生，不再为每个状态单独提供色值：

| 用途               | 工具类                | 浅色叠加透明度 | 深色叠加透明度 |
| ------------------ | --------------------- | -------------- | -------------- |
| 悬停               | `bg-surface-hover`    | 3%             | 4%             |
| 持续选中、当前状态 | `bg-surface-selected` | 5%             | 6%             |
| 按下               | `bg-surface-pressed`  | 7%             | 8%             |
| 非交互填充         | `bg-surface-fill`     | —              | —              |

区分规则：

- 悬停、选中、按下分别使用 `surface-hover`、`surface-selected`、`surface-pressed`，三者不要互相代替。`surface-pressed` 只表示按下，不表示选中。
- 选中项在悬停时保持选中背景；展开或打开状态的触发器使用 `bg-surface-selected`，让它与未激活状态有区别。
- `surface-subtle`、`surface-muted` 只用于静态层；计数徽标、开关轨道、指示点这类非交互填充使用 `surface-fill`。
- 分隔线和边框使用 `border-*`，不要拿 `border` 或 `foreground-*` 当交互态背景色。
- 覆盖色由高级变量 `--ui-color-mix` 叠加透明度得出：浅色外观叠加黑色、深色外观叠加白色，因此在任意表面和内置主题上都能保持一致的交互强度。三个状态的透明度分别来自外观作用域的 `--ui-surface-hover-alpha`、`--ui-surface-selected-alpha` 和 `--ui-surface-pressed-alpha`，默认值即上表；它们不是 `UITheme` 资源或主题编辑器里的配置项，需要在自己的页面内整体调整交互强度时覆盖这三个变量即可。

### 控件与标签尺寸

控件尺寸与 Nuxt UI 一样分为 `xs`、`sm`、`md`、`lg`、`xl` 五档，`md` 为默认值。按钮、输入框和选择器在同一档位下高度一致，并排放置时不会出现 1 到 2 像素的错位。标签使用另一套更紧凑的五档尺寸，同样以 `md` 为默认值。

| 档位 | 控件高度 | 标签高度 |
| ---- | -------- | -------- |
| `xs` | `24px`   | `16px`   |
| `sm` | `28px`   | `20px`   |
| `md` | `32px`   | `24px`   |
| `lg` | `36px`   | `28px`   |
| `xl` | `40px`   | `32px`   |

Tailwind 和 UnoCSS preset 暴露同一组尺寸工具类：

| 分组       | 工具类示例                                           |
| ---------- | ---------------------------------------------------- |
| 控件尺寸   | `h-control-md`、`px-control-x-md`、`text-control-md` |
| 控件图标   | `size-control-icon-md`                               |
| 控件间距   | `gap-control-gap-md`                                 |
| 标签尺寸   | `h-tag-md`、`px-tag-x-md`、`text-tag-md`             |
| 标签图标   | `size-tag-icon-md`                                   |
| 标签间距   | `gap-tag-gap-md`                                     |
| 页面内边距 | `px-page-inline`、`py-page-block`                    |

`text-control-*` 和 `text-tag-*` 已经包含对应的行高，不需要再写 `leading-*`。控件和标签的图标与文字间距使用 `gap-control-gap-*`、`gap-tag-gap-*`，页面外壳的横向和纵向内边距使用 `px-page-inline`、`py-page-block`。页面内边距跟随响应式变量，同一个类在紧凑和常规断点下都会生效。页面的普通间距继续使用 Tailwind 默认的 4 像素刻度。不要在组件里写死 `h-9`、`px-3` 这类与控件尺寸相关的值。

禁用态统一使用 `disabled:opacity-disabled`，默认不透明度为 `0.5`，不要再用 `opacity-40` 到 `opacity-70` 这类临时取值；主题可以覆盖 `--ui-opacity-disabled` 统一调整所有禁用控件。

### 圆角

圆角由基础变量 `--ui-radius` 派生，默认值为 6px，各档位按固定比例计算：

| 工具类                       | 默认值 | 与基础值的关系 |
| ---------------------------- | ------ | -------------- |
| `rounded-xs`                 | 2px    | 三分之一       |
| `rounded-sm`                 | 4px    | 三分之二       |
| `rounded-base`、`rounded-md` | 6px    | 一倍（基础值） |
| `rounded-lg`                 | 8px    | 三分之四倍     |
| `rounded-xl`                 | 12px   | 两倍           |
| `rounded-2xl`                | 16px   | 三分之八倍     |
| `rounded-3xl`                | 24px   | 四倍           |

卡片、按钮、输入框等外层容器使用 `rounded-base`，内部元素按需选择更小的档位。优先使用工具类，不要写死像素值。基础值不能被 3 整除时会出现小数，例如把 `--ui-radius` 设为 8px，`rounded-sm` 为 5.33px、`rounded-lg` 为 10.67px；需要整数档位时使用能被 3 整除的基础值。

### 覆盖变量

需要为插件页面设置自己的品牌色时，在插件页面的根元素上局部覆盖语义变量：

```css
.my-plugin-panel {
  --ui-color-primary: #7c5cff;
}
```

覆盖可以放在任意容器上，Tailwind 工具类在使用处计算派生颜色，因此容器内的 `bg-primary-soft`、`text-primary-strong` 会一起变化。焦点环 `--ui-color-ring` 默认跟随 `--ui-color-primary`，主色变化后焦点环和输入框聚焦边框也会跟着变化；需要更高对比度时可以单独覆盖 `--ui-color-ring`。覆盖状态色时要同时提供对应的前景色，例如 `--ui-color-primary` 与 `--ui-color-primary-foreground`，否则文字和背景可能失去对比度。

手写 CSS 直接读取 `--ui-color-primary-soft`、`--ui-color-primary-strong` 这类派生变量时，读取的是根作用域预先计算好的值，局部覆盖 `--ui-color-primary` 不会让它们一起变化。需要随容器主色变化时，在 CSS 中使用 `color-mix(in oklab, var(--ui-color-primary) 12%, transparent)` 或 `oklch(from ...)` 现算，或者在容器内重新声明用到的派生变量。

圆角的计算方式与颜色不同：`--ui-radius-*` 在声明 `--ui-radius` 的位置一次性算好。容器内只设置 `--ui-radius` 时，只有 `rounded-base` 会变化，继承来的 `rounded-sm`、`rounded-lg` 等仍是原值。需要在容器内调整圆角时，同时重新声明要使用的派生档位，例如 `--ui-radius-sm`、`--ui-radius-lg`。整个站点的圆角由主题统一控制，插件不要在 `:root` 上修改宿主变量。

只覆盖 `--ui-color-*`、`--ui-radius-*`、`--ui-font-*` 等语义变量，并且只作用在自己的容器内。以 `--v-` 开头的是组件内部状态变量，不属于主题接口。

`gray`、`green`、`red` 等灰阶和调色板别名从未随 2.28.0 发布，现在 `text-gray-500`、`bg-gray-50` 等工具类回退到 Tailwind 自带的静态调色板，和 2.27 一样不会跟随主题，不要再用它们表达主题色。需要跟随外观和主题的颜色时，使用 `bg-surface-muted`、`text-foreground-secondary`、`bg-primary-soft` 这类语义化工具类。

### 外观与控制台主题

从 2.28 开始，Halo 同时提供浅色和深色外观，用户可以在控制台和个人中心左下角的菜单中切换。外观由 `data-theme` 表示，取值为 `light` 或 `dark`，上一节的 `dark` 变体映射就是为它准备的。

控制台和个人中心使用的配色由控制台主题（`UITheme` 资源）提供，不再是固定的 CSS 预设。Halo 内置 `default`、`catppuccin`、`flexoki` 和 `graphite` 四个主题，其中 Catppuccin 在浅色外观下使用 Latte，在深色外观下使用 Mocha，Graphite 使用 shadcn 默认的中性配色。管理员可以为控制台和个人中心分别设置默认外观以及浅色、深色主题，插件也可以提供自己的 `UITheme` 主题；用户能否切换外观和主题由管理员决定。

主题可以覆盖任意语义变量，不只是颜色，圆角、字体和阴影等变量同样可以覆盖。悬停、选中、按下这三个交互状态由 `--ui-color-mix` 和各外观的透明度变量派生，不通过 `UITheme` 资源单独设置。当前主题的变量由宿主注入页面，插件不需要为主题写专门的样式，也不要把主题名或主题特有的取值写进插件：继续只使用语义变量，插件就会跟随外观和主题一起变化。

插件样式只需要关心 `data-theme`。活动主题的名称仍会写入 `data-theme-preset`，但主题可能来自内置、插件或管理员自定义，名称并不固定，因此不要依赖具体取值。确实需要为某个主题单独调整插件页面时，选择器可以写成 `[data-theme-preset="catppuccin"][data-theme="dark"]`，但这类覆盖会随主题变化而失效，优先的做法仍是使用语义变量。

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

## 渲染富文本内容 {#content-css}

插件在 Console 或用户中心展示文章摘要、通知正文等富文本时，使用 `@halo-dev/content-css` 统一排版，并搭配 Halo UI 预设让内容跟随宿主的设计变量和 `data-theme` 外观切换：

```bash
pnpm add @halo-dev/content-css@2.28.0
```

```css title="src/content.css"
@import "@halo-dev/content-css/content.css"
  layer(halo-plugins.<pluginId>.content);
@import "@halo-dev/content-css/presets/halo-ui.css"
  layer(halo-plugins.<pluginId>.content);
```

给承载富文本的元素添加 `halo-content` 类即可。两个文件必须使用同一个 `layer()`，并且预设要写在 `content.css` 之后，否则预设无法覆盖默认变量。如果同一份样式入口还引入了 Tailwind utilities，要把内容样式的 `@import` 放在 `tailwindcss/utilities.css` 之前，让 `halo-plugins.<pluginId>.utilities` 排在 `halo-plugins.<pluginId>.content.components` 之后，工具类才能直接覆盖内容默认样式。

`@halo-dev/content-css` 内部使用 `@layer components` 组织规则。上面的写法会把它们嵌套到 `halo-plugins.<pluginId>.content.components`，仍然位于插件层内；不要省略 `layer()`，否则这些规则会进入宿主的 `components` 层，绕过插件层隔离并压过插件的其他样式。完整的内容样式、紧凑排版和变量说明见[内容样式](../../../theme/content-styles.md)。

## 构建后自检 {#checklist}

对产物（例如 `dist/style.css`）确认：

- 所有 `@layer` 名称都以 `halo-plugins` 开头。
- 层外没有规则块，`@property`、`@keyframes`、`@font-face` 除外。
- 没有改变宿主的 `:root`、`html`、`body`、`*` 全局规则。
- 没有定义宿主的主题变量 `--ui-*`、`--spacing`、`--font-*`、`--default-*`、`--color-*`、`--text-*`、`--radius-*`、`--shadow-*`（带插件前缀的变量和 UnoCSS 专用别名除外）。
- `@property`、`@keyframes`、`@font-face` 的名称都带插件前缀，没有 `--tw-*`、`--un-*` 这类与宿主共用的全局名称。
- `@import`（如果有）在最前面并且带 `layer()`。

```bash
rg -n '@layer' dist/style.css
rg -n ':root|^html|^body|^\*' dist/style.css
rg -n '@property|@keyframes|@font-face' dist/style.css
```

## 相关说明

- 组件使用语义颜色的属性和变体见[按钮](../../api-reference/ui/base-components/button.md)、[标签](../../api-reference/ui/base-components/tag.md)和[提示](../../api-reference/ui/base-components/alert.md)。
- 富文本内容样式见[内容样式](../../../theme/content-styles.md)，插件中的分层接入方式见[渲染富文本内容](#content-css)。
- 设计变量的完整取值、派生规则和迁移约定由 Halo 仓库中的 `ui/docs/design-tokens/README.md` 维护，随 Halo 版本更新。
