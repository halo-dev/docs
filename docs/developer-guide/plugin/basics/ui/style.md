---
title: 样式与设计变量
description: 使用 @halo-dev/design-tokens 的语义化 CSS 变量、Tailwind 工具类和控件尺寸，让插件界面与 Halo Console、用户中心保持一致的配色、边框、圆角和密度
---

从 2.28.0 开始，Console、用户中心、编辑器和插件共用同一套设计变量，由 `@halo-dev/design-tokens` 提供。插件在构建时只引用变量名，取值由 Halo 宿主在运行时注入，因此宿主调整主题后插件不需要重新构建。

## 引入

安装与 Halo 版本一致的设计变量包：

```bash
pnpm add -D @halo-dev/design-tokens@2.28.0
```

宿主已经声明了全部变量，插件的样式入口只需要引入 Tailwind 映射：

```css
@import "tailwindcss";
@import "@halo-dev/design-tokens/tailwind.css";
```

不要再引入 `@halo-dev/design-tokens/tokens.css` 或 `base.css`。前者是宿主声明变量值的地方，后者是宿主的全局基础样式，重复引入会让插件页面脱离宿主主题。只有在 Storybook、独立预览页面等脱离宿主的场景才需要把三个文件一起引入。

使用 UnoCSS 时改为引入 preset。Halo 以 `data-theme` 标记主题，不使用 `.dark` 类，因此需要把 `dark` 变体指向 `[data-theme="dark"]`，否则 `dark:` 会生成永远不会匹配的 `.dark` 选择器：

```ts
import { defineConfig, presetWind3 } from "unocss";
import presetHaloDesignTokens from "@halo-dev/design-tokens/unocss";

export default defineConfig({
  presets: [
    presetWind3({
      dark: {
        dark: '[data-theme="dark"]',
      },
    }),
    presetHaloDesignTokens(),
  ],
});
```

使用 `presetWind4` 时，为 preset 传入 `{ preset: "wind4" }` 切换到 Wind4 的主题键映射，并关闭 UnoCSS 的 reset：宿主已经提供全局重置，插件不应影响宿主和其他插件的样式。

```ts
import { defineConfig, presetWind4 } from "unocss";
import presetHaloDesignTokens from "@halo-dev/design-tokens/unocss";

export default defineConfig({
  presets: [
    presetWind4({
      dark: {
        dark: '[data-theme="dark"]',
      },
      preflights: {
        reset: false,
      },
    }),
    presetHaloDesignTokens({ preset: "wind4" }),
  ],
});
```

两种映射生成相同的工具类名称，默认仍为 Wind3。preset 只生成与 Tailwind 同名的工具类，不重复声明变量，因此仍然依赖宿主注入。

## 使用语义化工具类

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

实心组件必须显式配对前景色，例如 `bg-primary text-primary-foreground`；浅色背景上的彩色文字使用 `*-strong`，不要使用低对比度的 `*-500` 灰阶。卡片和按钮的圆角统一使用 `rounded-base` 或由其派生的 `rounded-*`，不要写死像素值。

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

## 交互状态

从 2.28.0 开始，中性表面按静态层、悬停、选中、按下和非交互填充分开提供工具类，不要再用静态表面或边框色表达交互状态：

| 用途                                          | 工具类                      |
| --------------------------------------------- | --------------------------- |
| 凸起或有边框表面的悬停                        | `bg-surface-hover-subtle`   |
| 标准悬停                                      | `bg-surface-hover`          |
| 静止填充已是 `bg-surface-muted` 的控件悬停    | `bg-surface-hover-strong`   |
| 持续选中、当前状态                            | `bg-surface-selected`       |
| 中性可交互表面的按下                          | `bg-surface-pressed`        |
| 悬停填充已是 `bg-surface-hover-strong` 的按下 | `bg-surface-pressed-strong` |
| 非交互填充                                    | `bg-surface-fill`           |

区分规则：

- 悬停、选中、按下分别使用 `surface-hover*`、`surface-selected`、`surface-pressed*`，三者不要互相代替。`surface-pressed` 只表示按下，不表示选中。
- 选中项在悬停时保持选中背景；展开或打开状态的触发器使用 `bg-surface-selected`，让它与未激活状态有区别。
- `surface-subtle`、`surface-muted` 只用于静态层；计数徽标、开关轨道、指示点这类非交互填充使用 `surface-fill`。
- 分隔线和边框使用 `border-*`，不要拿 `border` 或 `foreground-*` 当交互态背景色。
- 默认情况下交互色与静态灰阶共用同一档色值，主题可以单独调整 `surface-hover*`、`surface-selected` 和 `surface-pressed*`。

## 控件与标签尺寸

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

## 圆角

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

## 覆盖变量

需要为插件页面设置自己的品牌色时，在插件页面的根元素上覆盖语义变量：

```css
.my-plugin-panel {
  --ui-color-primary: #7c5cff;
}
```

覆盖可以放在任意容器上，Tailwind 工具类在使用处计算派生颜色，因此容器内的 `bg-primary-soft`、`text-primary-strong` 会一起变化。焦点环 `--ui-color-ring` 从 `--ui-color-primary-strong` 派生，主色变化后焦点环也会跟着变化，并保持和表面至少 3:1 的对比度。覆盖状态色时要同时提供对应的前景色，例如 `--ui-color-primary` 与 `--ui-color-primary-foreground`，否则文字和背景可能失去对比度。

圆角的计算方式与颜色不同：`--ui-radius-*` 在声明 `--ui-radius` 的位置一次性算好。容器内只设置 `--ui-radius` 时，只有 `rounded-base` 会变化，继承来的 `rounded-sm`、`rounded-lg` 等仍是原值。需要整体调整圆角时在 `:root` 上覆盖：

```css
:root {
  --ui-radius: 8px;
}
```

如果只能在容器内覆盖，需要同时重新声明要使用的派生档位，例如 `--ui-radius-sm`、`--ui-radius-lg`。

只覆盖 `--ui-color-*`、`--ui-radius-*`、`--ui-font-*` 等语义变量。以 `--v-` 开头的是组件内部状态变量，不属于主题接口。

2.28 开发期间曾短暂提供一套跟随主题的 `gray`、`green`、`red` 等灰阶和调色板别名，但它们在 2.28.0 发布前已经被移除。现在 `text-gray-500`、`bg-gray-50` 等工具类回退到 Tailwind 自带的静态调色板，和 2.27 一样不会跟随主题，不要再用它们表达主题色。需要跟随外观和主题的颜色时，使用 `bg-surface-muted`、`text-foreground-secondary`、`bg-primary-soft` 这类语义化工具类。

## 外观与控制台主题

从 2.28 开始，Halo 同时提供浅色和深色外观，用户可以在控制台和个人中心左下角的菜单中切换。外观由 `data-theme` 表示，取值为 `light` 或 `dark`，上一节的 `dark` 变体映射就是为它准备的。

控制台和个人中心使用的配色由控制台主题（`UITheme` 资源）提供，不再是固定的 CSS 预设。Halo 内置 `default`、`catppuccin`、`flexoki` 和 `graphite` 四个主题，其中 Catppuccin 在浅色外观下使用 Latte，在深色外观下使用 Mocha，Graphite 使用 shadcn 默认的中性配色。管理员可以为控制台和个人中心分别设置默认外观以及浅色、深色主题，插件也可以提供自己的 `UITheme` 主题；用户能否切换外观和主题由管理员决定。

主题可以覆盖任意语义变量，不只是颜色，圆角、字体和阴影等变量同样可以覆盖。当前主题的变量由宿主注入页面，插件不需要为主题写专门的样式，也不要把主题名或主题特有的取值写进插件：继续只使用语义变量，插件就会跟随外观和主题一起变化。

插件样式只需要关心 `data-theme`。活动主题的名称仍会写入 `data-theme-preset`，但主题可能来自内置、插件或管理员自定义，名称并不固定，因此不要依赖具体取值。确实需要为某个主题单独调整插件页面时，选择器可以写成 `[data-theme-preset="catppuccin"][data-theme="dark"]`，但这类覆盖会随主题变化而失效，优先的做法仍是使用语义变量。

## 相关说明

- 组件的语义色属性与变体见[按钮](../../api-reference/ui/base-components/button.md)、[标签](../../api-reference/ui/base-components/tag.md)和[提示](../../api-reference/ui/base-components/alert.md)。
- 设计变量的取值、派生规则和迁移约定由 Halo 仓库中的 `ui/docs/design-tokens/README.md` 维护，随 Halo 版本更新。
