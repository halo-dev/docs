---
title: VBadge 徽标
description: 使用 VBadge 在 Halo 插件中展示计数、短文本、状态点和图标徽标，支持语义色、三种变体与尺寸，可独立使用或叠加在头像、按钮等元素上
---

`VBadge` 用于展示紧凑的计数、短文本或状态提示。

从 2.28.0 开始，`@halo-dev/components` 提供 `VBadge`。它有三种用法：显示数字或短文本、显示一个纯色圆点、通过插槽放置图标或其他内容。不传默认插槽时独立显示；传入默认插槽时，徽标叠加在被包裹元素的右上角。

## 引入

```ts
import { VBadge } from "@halo-dev/components";
```

## 示例

### 计数

`count` 接受数字或字符串。数字超过 `max`（默认 `99`）时显示为 `{max}+`（默认 `99+`），完整数值仍保留给读屏软件；数字 `0` 默认不显示，设置 `showZero` 后显示。

```vue preview
<script lang="ts" setup>
import { VBadge, VSpace } from "@halo-dev/components";
</script>

<template>
  <VSpace>
    <VBadge :count="0" />
    <VBadge :count="0" show-zero />
    <VBadge :count="5" />
    <VBadge :count="150" />
  </VSpace>
</template>
```

### 短文本

传入字符串时不按数字截断，原样显示，适合 `New`、`Beta` 这类简短的标记。

```vue preview
<script lang="ts" setup>
import { VBadge } from "@halo-dev/components";
</script>

<template>
  <VBadge count="New" />
</template>
```

### 叠加在元素上

传入默认插槽时，徽标绝对定位在被包裹元素的右上角，适合放在头像、按钮或图标上。叠加场景通常同时设置 `ring`，用一圈与表面背景同色（`--ui-color-surface`）的描边把徽标和下面的元素分开。

```vue preview
<script lang="ts" setup>
import { VAvatar, VBadge } from "@halo-dev/components";
</script>

<template>
  <VBadge :count="3" ring>
    <VAvatar alt="用户" />
  </VBadge>
</template>
```

### 状态点

设置 `dot` 后只渲染一个圆点，不再显示数字；与 `#content` 同时使用时忽略 `dot`。圆点颜色由 `color` 决定。

```vue preview
<script lang="ts" setup>
import { VAvatar, VBadge, VSpace } from "@halo-dev/components";
</script>

<template>
  <VSpace>
    <VBadge dot color="success" />
    <VBadge dot color="warning" />
    <VBadge dot color="danger" />
    <VBadge dot color="success" ring>
      <VAvatar alt="用户" />
    </VBadge>
  </VSpace>
</template>
```

### 图标内容

通过 `#content` 插槽放置图标或其他内容，图标尺寸随 `size` 缩放。此时 `count` 和 `dot` 都不再生效。

```vue preview
<script lang="ts" setup>
import { IconTimerLine, VAvatar, VBadge } from "@halo-dev/components";
</script>

<template>
  <VBadge label="定时发布" ring>
    <template #content>
      <IconTimerLine />
    </template>
    <VAvatar alt="用户" />
  </VBadge>
</template>
```

### 颜色、变体与尺寸

`color` 使用语义色。`variant` 决定填充方式：`solid` 为实心背景，`soft` 为浅色背景（默认），`outline` 只显示描边和同色文字。`size` 支持 `xs`、`sm`（默认）和 `md`，圆点的直径与图标尺寸随之变化。

```vue preview
<script lang="ts" setup>
import { VBadge, VSpace } from "@halo-dev/components";
</script>

<template>
  <VSpace direction="column" align="start">
    <VSpace>
      <VBadge :count="12" color="primary" />
      <VBadge :count="12" color="success" />
      <VBadge :count="12" color="warning" />
      <VBadge :count="12" color="danger" />
    </VSpace>
    <VSpace>
      <VBadge :count="12" color="primary" variant="solid" />
      <VBadge :count="12" color="primary" variant="outline" />
      <VBadge :count="8" size="xs" />
      <VBadge :count="8" size="md" />
    </VSpace>
  </VSpace>
</template>
```

## 无障碍

- 计数徽标把显示的数字作为文本交给读屏软件；被 `max` 截断时，读屏软件读到的是完整数值。
- 只显示圆点或图标内容的徽标对读屏软件隐藏，需要说明含义时通过 `label` 提供无障碍名称。
- 叠加使用时，徽标不接收指针事件，不影响被包裹元素的交互。

## Props

| 属性       | 类型                                                                     | 默认值      | 说明                                     |
| ---------- | ------------------------------------------------------------------------ | ----------- | ---------------------------------------- |
| `color`    | `"primary" \| "neutral" \| "success" \| "warning" \| "info" \| "danger"` | `"neutral"` | 语义色                                   |
| `variant`  | `"solid" \| "soft" \| "outline"`                                         | `"soft"`    | 实心背景、浅色背景或描边                 |
| `size`     | `"xs" \| "sm" \| "md"`                                                   | `"sm"`      | 尺寸                                     |
| `count`    | `number \| string`                                                       | `undefined` | 计数或短文本                             |
| `max`      | `number`                                                                 | `99`        | 数字上限，超出时显示为 `{max}+`          |
| `showZero` | `boolean`                                                                | `false`     | 计数为 0 时是否显示                      |
| `dot`      | `boolean`                                                                | `false`     | 是否只显示圆点，忽略 `count`             |
| `rounded`  | `boolean`                                                                | `false`     | 是否显示为胶囊形                         |
| `ring`     | `boolean`                                                                | `false`     | 是否在徽标外增加一圈与表面背景同色的描边 |
| `label`    | `string`                                                                 | `undefined` | 无障碍名称，圆点和图标徽标建议始终提供   |

## Slots

| 插槽      | 说明                                       |
| --------- | ------------------------------------------ |
| `default` | 被叠加的元素，存在时徽标定位在其右上角     |
| `content` | 自定义徽标内容，如图标；尺寸随 `size` 缩放 |

## 与 VStatusDot、VTag 的区别

- `VBadge` 用于紧凑的计数、圆点和图标提示，既能独立显示，也能叠加在其他元素上。
- `VStatusDot` 用于「圆点 + 状态文字」的状态说明，文字是主要内容。
- `VTag` 的 `dot` 属性用于在带文字的标签前加一个状态圆点，适合「状态 + 标签」的一体式标记。
