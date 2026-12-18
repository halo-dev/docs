---
title: VStatusDot 状态点
description: 使用 VStatusDot 在 Halo 插件中展示运行状态，支持六种语义颜色、尺寸、自定义颜色、无障碍名称和动画效果
---

`VStatusDot` 用一个小圆点表示状态，常用于展示插件、服务器或任务的运行情况。

从 2.28.0 开始，`VStatusDot` 使用 `color` 表示语义颜色，接受 `primary`、`neutral`、`danger`、`success`、`warning` 和 `info`，不设置时使用 `success`；自定义 CSS 颜色改用 `customColor`，并新增 `size`、`label` 和 `title` 属性。原有的 `state` 继续有效但已废弃，计划在 2.31 移除，开发模式下使用会输出警告；同时传入时 `color` 优先，旧的 `default` 和 `error` 分别映射为 `neutral` 和 `danger`。圆点本身对辅助技术隐藏，状态说明通过 `label` 或 `text` 提供。

## 引入

```ts
import { VStatusDot } from "@halo-dev/components";
```

## 示例

### 不同颜色

`color` 决定圆点的语义颜色，从 2.28.0 开始提供六种取值。`neutral` 适合未知、未开始等中性状态，`info` 适合已暂停、待确认等提示信息：

```vue preview
<script lang="ts" setup>
import { VSpace, VStatusDot } from "@halo-dev/components";
</script>

<template>
  <VSpace wrap>
    <VStatusDot color="neutral" text="未知" />
    <VStatusDot color="primary" text="已发布" />
    <VStatusDot color="success" text="运行中" />
    <VStatusDot color="warning" text="有警告" />
    <VStatusDot color="info" text="已暂停" />
    <VStatusDot color="danger" text="已停止" />
  </VSpace>
</template>
```

### 动画效果

从 2.28.0 开始，颜色和动画相互独立：通过 `animate` 可以为任意颜色开启呼吸动画，进行中的操作可以使用 `color="info"` 配合 `animate`：

```vue preview
<script lang="ts" setup>
import { VSpace, VStatusDot } from "@halo-dev/components";
</script>

<template>
  <VSpace>
    <VStatusDot color="info" animate text="发布中" />
    <VStatusDot color="success" animate text="正在运行" />
  </VSpace>
</template>
```

动画遵循系统的「减弱动态效果」设置，用户在操作系统中开启后，圆点不再播放动画。

### 不同尺寸

```vue preview
<script lang="ts" setup>
import { VSpace, VStatusDot } from "@halo-dev/components";
</script>

<template>
  <VSpace direction="column" align="start">
    <VStatusDot size="sm" text="小尺寸" />
    <VStatusDot size="md" text="默认尺寸" />
  </VSpace>
</template>
```

### 自定义颜色

`customColor` 直接设置圆点的 CSS 颜色，支持任何 CSS 颜色值，会覆盖 `color` 和 `state` 对应的颜色；语义仍由 `color` 决定。从 2.28.0 开始，`color` 只接受语义颜色，自定义颜色请使用 `customColor`：

```vue preview
<script lang="ts" setup>
import { VSpace, VStatusDot } from "@halo-dev/components";
</script>

<template>
  <VSpace>
    <VStatusDot color="neutral" custom-color="#8B5CF6" text="自定义颜色" />
    <VStatusDot
      color="info"
      animate
      custom-color="#8B5CF6"
      text="自定义颜色的进行中"
    />
  </VSpace>
</template>
```

### 没有可见文字时的说明

当圆点旁不显示文字（例如放在列表项的标题后面）时，用 `label` 提供说明。`label` 会作为无障碍名称供屏幕阅读器朗读，并作为鼠标悬停提示显示；由于圆点本身不可聚焦，键盘用户需要通过页面中的可见文字或其他可聚焦控件获知状态：

```vue preview
<script lang="ts" setup>
import { VSpace, VStatusDot } from "@halo-dev/components";
</script>

<template>
  <VSpace direction="column" align="start">
    <VStatusDot color="info" animate label="发布中" />
    <VStatusDot color="warning" label="删除中" />
  </VSpace>
</template>
```

`label` 只在没有 `text` 或 `text` 插槽时输出到 DOM，避免同一句说明被朗读两次。若已经提供了可见文字，`label` 仅作为悬停提示使用。

### 自定义文字

```vue preview
<script lang="ts" setup>
import { VStatusDot } from "@halo-dev/components";
</script>

<template>
  <VStatusDot color="warning">
    <template #text>
      <span class="text-xs text-warning-strong">磁盘空间不足</span>
    </template>
  </VStatusDot>
</template>
```

## Props

| 属性          | 类型                                                                                             | 默认值      | 说明                                                                                                                                               |
| ------------- | ------------------------------------------------------------------------------------------------ | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `color`       | `"primary" \| "neutral" \| "danger" \| "success" \| "warning" \| "info" \| "default" \| "error"` | `"success"` | 语义颜色，决定圆点颜色，从 2.28.0 开始支持；同时传入时优先于 `state`。兼容值 `default` 和 `error` 分别映射为 `neutral` 和 `danger`，并输出废弃警告 |
| `customColor` | `string`                                                                                         | `undefined` | 自定义 CSS 颜色，覆盖 `color` 和 `state` 对应的颜色，从 2.28.0 开始支持                                                                            |
| `animate`     | `boolean`                                                                                        | `false`     | 是否显示呼吸动画                                                                                                                                   |
| `text`        | `string`                                                                                         | `undefined` | 圆点旁的状态文字                                                                                                                                   |
| `size`        | `"sm" \| "md"`                                                                                   | `"md"`      | 圆点尺寸，从 2.28.0 开始支持                                                                                                                       |
| `label`       | `string`                                                                                         | `undefined` | 无障碍名称，同时作为悬停提示；没有可见文字时才输出到 DOM，从 2.28.0 开始支持                                                                       |
| `title`       | `string`                                                                                         | `undefined` | 浏览器原生 `title` 属性，用于需要原生提示的场景，从 2.28.0 开始支持                                                                                |
| `state`       | `"default" \| "success" \| "warning" \| "error"`                                                 | `undefined` | 已废弃，请使用 `color`；计划在 2.31 移除，开发模式下使用会输出警告。`default` 映射为 `neutral`，`error` 映射为 `danger`                            |

## Slots

| 插槽   | 说明           |
| ------ | -------------- |
| `text` | 自定义状态文字 |

## 无障碍

- 圆点本身带有 `aria-hidden="true"`，状态由可见文字、`label` 或调用方提供的 `v-tooltip` 传达，不要只用颜色表示状态。
- 圆点的颜色通过 `--status-dot-color` 变量输出。语义色直接使用对应的 `--ui-color-*` 变量：`neutral` 使用 `--ui-color-foreground-subtle`，`warning` 直接使用 `--ui-color-warning`，与 `VTag`、`VBadge` 的状态圆点一致。
- 动画遵循 `prefers-reduced-motion`，用户开启「减弱动态效果」后圆点不再播放动画。
