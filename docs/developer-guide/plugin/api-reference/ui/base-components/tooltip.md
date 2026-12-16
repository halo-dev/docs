---
title: Tooltip 文字提示
description: 使用 v-tooltip 指令或 VTooltipComponent 在 Halo 插件中为元素添加悬停提示
---

文字提示用于在用户悬停或聚焦元素时，展示简短的说明文字。

从 Halo 2.28.0 开始，`VTooltipComponent` 和 `v-tooltip` 基于 [Reka UI](https://reka-ui.com/docs/components/tooltip) 的 Tooltip 实现，不再依赖 floating-vue。组件和指令的导出、`#popper` 插槽、`show()`/`hide()` 方法以及 `shown` 受控状态保持不变，已有用法无需修改。此前的版本重新导出了 [floating-vue](https://floating-vue.starpad.dev/) 的 Tooltip 组件和指令。

## 引入

```ts
import { VTooltipComponent, vTooltip } from "@halo-dev/components";
```

## 示例

### 使用指令

```vue preview
<script lang="ts" setup>
import { IconDeleteBin, VButton, vTooltip } from "@halo-dev/components";
</script>

<template>
  <VButton
    v-tooltip="'删除这条记录'"
    type="danger"
    shape="circle"
    aria-label="删除"
  >
    <IconDeleteBin />
  </VButton>
</template>
```

### 使用组件

```vue preview
<script lang="ts" setup>
import { VButton, VTooltipComponent } from "@halo-dev/components";
</script>

<template>
  <VTooltipComponent placement="top">
    <VButton>悬停查看提示</VButton>
    <template #popper> 这是一个文字提示 </template>
  </VTooltipComponent>
</template>
```

### 不同位置

```vue preview
<script lang="ts" setup>
import { VButton, VSpace, VTooltipComponent } from "@halo-dev/components";
</script>

<template>
  <VSpace>
    <VTooltipComponent placement="top">
      <VButton size="sm">上方</VButton>
      <template #popper>上方提示</template>
    </VTooltipComponent>
    <VTooltipComponent placement="bottom">
      <VButton size="sm">下方</VButton>
      <template #popper>下方提示</template>
    </VTooltipComponent>
    <VTooltipComponent placement="left">
      <VButton size="sm">左侧</VButton>
      <template #popper>左侧提示</template>
    </VTooltipComponent>
    <VTooltipComponent placement="right">
      <VButton size="sm">右侧</VButton>
      <template #popper>右侧提示</template>
    </VTooltipComponent>
  </VSpace>
</template>
```

## VTooltipComponent Props

`VTooltipComponent` 的常用属性如下：

| 属性        | 类型                       | 默认值                   | 说明                                                                  |
| ----------- | -------------------------- | ------------------------ | --------------------------------------------------------------------- |
| `placement` | `string`                   | `"top"`                  | 提示位置，支持 `top`、`bottom`、`left`、`right` 及其 `-start`、`-end` |
| `distance`  | `number`                   | `5`                      | 提示与元素的间距                                                      |
| `skidding`  | `number`                   | `0`                      | 沿对齐轴方向的偏移                                                    |
| `delay`     | `number \| { show, hide }` | `{ show: 200, hide: 0 }` | 显示与隐藏的延迟，单位为毫秒                                          |
| `disabled`  | `boolean`                  | `false`                  | 是否禁用提示                                                          |
| `shown`     | `boolean`                  | `false`                  | 是否显示提示，支持 `v-model:shown`                                    |

行为变化：`triggers` 属性为兼容旧代码保留，但 Reka UI 的 Tooltip 只在悬停和聚焦时打开，与其他 floating-vue 特有属性（`autoHide`、`handleResize`、`instantMove`、`eagerMount`、`disposeTimeout`、`popperTriggers`）一样不再影响行为。需要点击展开的浮层请改用 [VPopover](./popover.md)。

## 指令

`v-tooltip` 可以直接传字符串作为提示内容，也可以传对象配置 `content`、`html`、`placement`、`delay`、`triggers`、`disabled` 等选项；`html` 为 `true` 时按 HTML 渲染内容，`content` 传函数时会等待它返回的文本或 Promise。

```vue
<script lang="ts" setup>
import { IconDeleteBin } from "@halo-dev/components";
</script>

<template>
  <IconDeleteBin v-tooltip="{ content: '删除此文档', placement: 'bottom' }" />
</template>
```

| 指令        | 示例                     | 说明                 |
| ----------- | ------------------------ | -------------------- |
| `v-tooltip` | `v-tooltip="'提示内容'"` | 在元素上添加文字提示 |

## Slots

| 插槽      | 说明           |
| --------- | -------------- |
| `default` | 触发提示的元素 |
| `popper`  | 提示内容       |

## 受控显示状态

`shown` 一旦传入（包括显式传入 `false`），提示就进入受控模式，推荐使用 `v-model:shown` 绑定。受控模式下悬停或聚焦触发显示与隐藏、调用组件实例的 `show()`、`hide()` 都只会发出 `update:shown(true/false)` 请求，不会自行改变显示状态；父组件不更新 `shown` 时提示保持原状态。不传 `shown` 时由组件自己管理显示状态。`disabled` 为 `true` 时提示始终保持隐藏，受控的 `shown` 也不会覆盖禁用状态，调用 `show()` 也不会发出请求。
