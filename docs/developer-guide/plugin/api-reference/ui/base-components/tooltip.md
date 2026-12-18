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
    color="danger"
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

| 属性          | 类型                                            | 默认值                   | 说明                                                                                                       |
| ------------- | ----------------------------------------------- | ------------------------ | ---------------------------------------------------------------------------------------------------------- |
| `theme`       | `string`                                        | `undefined`              | 提示主题；设为 `dropdown` 时允许悬停在提示内容上，默认显示延迟为 `0`                                       |
| `placement`   | `string`                                        | `"top"`                  | 提示位置，支持 `top`、`bottom`、`left`、`right` 及其 `-start`、`-end`                                      |
| `distance`    | `number`                                        | `5`                      | 提示与元素的间距                                                                                           |
| `skidding`    | `number`                                        | `0`                      | 沿对齐轴方向的偏移                                                                                         |
| `delay`       | `number \| { show, hide }`                      | `{ show: 200, hide: 0 }` | 显示延迟，单位为毫秒；`theme="dropdown"` 时 `show` 默认为 `0`，`hide` 仅为兼容保留，移出触发元素时立即关闭 |
| `disabled`    | `boolean`                                       | `false`                  | 是否禁用提示                                                                                               |
| `shown`       | `boolean`                                       | `undefined`              | 是否显示提示；传入（包括显式传入 `false`）时为受控模式，支持 `v-model:shown`                               |
| `triggers`    | `string[]`                                      | `undefined`              | 触发方式，未传或包含 `hover`/`focus` 时响应悬停和聚焦；空数组或其他取值的行为见下方说明                    |
| `autoHide`    | `boolean \| ((event: Event) => boolean)`        | `true`                   | 点击提示外部时是否关闭；函数参数为原始指针事件，返回 `false` 时保持打开；按 Esc 始终关闭                   |
| `popperClass` | `string \| string[] \| Record<string, boolean>` | `undefined`              | 追加到弹出层的 class                                                                                       |
| `container`   | `string \| HTMLElement`                         | `undefined`              | 弹出层的 Teleport 目标，省略时挂载到 `body`                                                                |
| `boundary`    | `Element \| Element[]`                          | `undefined`              | 碰撞检测边界                                                                                               |
| `ariaId`      | `string`                                        | `undefined`              | 提示内容元素的 id                                                                                          |
| `strategy`    | `"absolute" \| "fixed"`                         | `undefined`              | 弹出层的定位策略                                                                                           |
| `arrow`       | `boolean`                                       | `true`                   | 是否显示箭头                                                                                               |

`VTooltipComponent` 由 Reka UI 驱动，响应悬停和键盘聚焦。未传 `triggers` 或传入包含 `hover`、`focus` 的数组时，悬停和聚焦都会打开提示（即使只写了其中一个）；传入空数组时关闭原生触发，只能通过 `show()`、`hide()`、`shown` 等编程方式控制；传入 `click`、`pointer`、`touch` 等不含 `hover`/`focus` 的值时，组件同样不再响应悬停和聚焦，并在开发环境输出警告，此时仍可调用 `show()`/`hide()`。需要点击打开或自定义触发事件的浮层请改用 [VPopover](./popover.md)，纯文字提示可使用 `v-tooltip`。

`showTriggers`、`hideTriggers`、`popperTriggers`、`handleResize`、`instantMove`、`eagerMount`、`disposeTimeout` 仅为兼容旧代码保留，不再影响行为，传入时在开发环境输出废弃警告。可悬停的提示内容可以使用 `theme="dropdown"`，交互式浮层请使用 [VPopover](./popover.md)。

## 指令

`v-tooltip` 可以直接传字符串作为提示内容，也可以传对象配置 `content`、`html`、`placement`、`delay`、`triggers`、`disabled` 等选项；`html` 为 `true` 时按 HTML 渲染内容，`content` 传函数时会等待它返回的文本或 Promise。

`content` 可以是字符串、数字，或返回文本、数字及其 Promise 的函数。数字 `0` 会正常显示，只有 `null`、`undefined`、`false` 和空字符串视为无内容。

`triggers` 支持 `hover`、`focus`、`click`、`touch`、`pointer`，未指定时默认为 `hover`、`focus`、`touch`；`theme` 为 `dropdown` 时默认只使用 `click`。当同一个事件同时用于显示和隐藏提示时（例如 `triggers: ["click"]` 或 `dropdown` 主题），重复触发会在显示和隐藏之间切换，再次点击即可关闭。

```vue preview
<script lang="ts" setup>
import { IconDeleteBin, vTooltip } from "@halo-dev/components";
</script>

<template>
  <IconDeleteBin
    v-tooltip="{ content: '删除此文档', placement: 'bottom' }"
    class="text-xl text-foreground-secondary"
  />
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
