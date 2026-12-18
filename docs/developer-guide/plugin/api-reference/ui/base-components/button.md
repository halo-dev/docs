---
title: 按钮
description: 使用 VButton 在 Halo 插件界面中触发操作，支持多种语义颜色、变体、尺寸、形状、加载状态、图标按钮、链接渲染以及路由跳转
---

按钮用于触发一个操作，例如提交表单、打开弹窗或跳转页面。

从 2.28.0 开始，`VButton` 使用 `color` 表示语义颜色、`variant` 表示视觉重量，并新增 `shape`、`label` 和 `as` 属性。没有默认插槽内容，且提供 `icon` 插槽或处于 `loading` 状态时，按钮会自动使用正方形布局。

`color` 接受 `primary`、`neutral`、`danger`、`success`、`warning` 和 `info`，不设置时使用 `neutral`；`variant` 接受 `solid`、`outline`、`soft` 和 `ghost`，省略时 `neutral` 和旧的 `default` 使用 `outline`，其他颜色（包括旧的 `secondary`）使用 `solid`。原有的 `type`、`circle` 和 `ghost` 继续有效，计划在 2.31 移除，开发模式下使用会输出警告。

## 引入

```ts
import { VButton } from "@halo-dev/components";
```

`color` 是 2.28.0 起的推荐写法，下面的示例均使用 `color` 和 `variant`。`type` 只是 `color` 的旧别名，不会改变原生 `<button>` 的 `type` 属性；需要让按钮提交或重置表单时，请使用 `nativeType`：

```vue preview
<script lang="ts" setup>
import { VButton, VSpace } from "@halo-dev/components";
</script>

<template>
  <VSpace>
    <VButton>中性按钮</VButton>
    <VButton color="primary">主要按钮</VButton>
    <VButton color="danger" variant="outline">删除</VButton>
  </VSpace>
</template>
```

## 示例

### 基础用法

```vue preview
<script lang="ts" setup>
import { VButton } from "@halo-dev/components";
</script>

<template>
  <VButton>按钮</VButton>
</template>
```

### 不同颜色

`color` 决定按钮的语义颜色。旧属性 `type` 已废弃，仅作为 `color` 的别名：`default` 映射为 `neutral` 并保留默认的 `outline` 变体，`secondary` 映射为 `neutral` 并保留默认的 `solid` 变体；其余与同名 `color` 一致。`color` 自身也接受兼容值 `default` 和 `secondary`，颜色同样映射为 `neutral`，开发模式下会输出警告。

```vue preview
<script lang="ts" setup>
import { VButton, VSpace } from "@halo-dev/components";
</script>

<template>
  <VSpace wrap>
    <VButton color="neutral">默认按钮</VButton>
    <VButton color="primary">主要按钮</VButton>
    <VButton color="success">成功按钮</VButton>
    <VButton color="danger">危险按钮</VButton>
  </VSpace>
</template>
```

### 原生表单类型

从 2.28.0 开始，`nativeType` 控制渲染为原生 `<button>` 时的 `type` 属性，默认是 `"button"`，可设为 `"submit"` 或 `"reset"`，用于提交或重置所在表单。非原生按钮不会渲染该属性。`route` 与 `nativeType="submit"` 不应同时使用，请明确选择路由跳转或表单提交。

```vue preview
<script lang="ts" setup>
import { VButton, VSpace } from "@halo-dev/components";
</script>

<template>
  <form @submit.prevent>
    <VSpace>
      <VButton native-type="submit" color="primary">提交</VButton>
      <VButton native-type="reset">重置</VButton>
    </VSpace>
  </form>
</template>
```

### 不同变体

`variant` 决定按钮的视觉重量：`solid` 为实心，`outline` 为描边，`soft` 为浅色底，`ghost` 为无底色和边框。四种变体都与颜色组合使用；不设置 `variant` 时，`neutral` 和 `default` 使用 `outline`，其他颜色（包括 `secondary`）使用 `solid`。

```vue preview
<script lang="ts" setup>
import { VButton, VSpace } from "@halo-dev/components";
</script>

<template>
  <VSpace direction="column" align="start">
    <VSpace>
      <VButton>取消</VButton>
      <VButton color="primary">保存设置</VButton>
      <VButton color="danger">删除</VButton>
    </VSpace>
    <VSpace>
      <VButton variant="soft">取消</VButton>
      <VButton variant="soft" color="primary">保存设置</VButton>
      <VButton variant="soft" color="danger">删除</VButton>
    </VSpace>
    <VSpace>
      <VButton variant="ghost">取消</VButton>
      <VButton variant="ghost" color="primary">保存设置</VButton>
      <VButton variant="ghost" color="danger">删除</VButton>
    </VSpace>
  </VSpace>
</template>
```

### 不同尺寸

```vue preview
<script lang="ts" setup>
import { VButton, VSpace } from "@halo-dev/components";
</script>

<template>
  <VSpace wrap>
    <VButton color="primary" size="lg">大号按钮</VButton>
    <VButton color="primary" size="md">中号按钮</VButton>
    <VButton color="primary" size="sm">小号按钮</VButton>
    <VButton color="primary" size="xs">超小按钮</VButton>
  </VSpace>
</template>
```

### 不同形状

`shape` 用于把按钮呈现为胶囊或圆形（`circle` 适合图标按钮）。`round` 与图标按钮的正方形布局可以组合使用。

```vue preview
<script lang="ts" setup>
import { IconAddCircle, VButton, VSpace } from "@halo-dev/components";
</script>

<template>
  <VSpace align="center">
    <VButton color="primary">默认</VButton>
    <VButton color="primary" shape="round">胶囊按钮</VButton>
    <VButton label="新建" color="primary" shape="circle">
      <template #icon>
        <IconAddCircle />
      </template>
    </VButton>
  </VSpace>
</template>
```

### 加载状态

```vue preview
<script lang="ts" setup>
import { ref } from "vue";
import { VButton } from "@halo-dev/components";

const loading = ref(false);

function handleClick() {
  loading.value = true;
  window.setTimeout(() => {
    loading.value = false;
  }, 1500);
}
</script>

<template>
  <VButton color="primary" :loading="loading" @click="handleClick">
    {{ loading ? "处理中" : "点击加载" }}
  </VButton>
</template>
```

### 禁用状态

```vue preview
<script lang="ts" setup>
import { VButton, VSpace } from "@halo-dev/components";
</script>

<template>
  <VSpace>
    <VButton disabled>禁用按钮</VButton>
    <VButton color="primary" disabled>禁用主要按钮</VButton>
    <VButton color="danger" disabled>禁用危险按钮</VButton>
  </VSpace>
</template>
```

### 图标按钮

图标可以放在 `icon` 插槽中，会为图标保留与文字的间距；也可以直接放在默认插槽中。没有默认插槽内容，且提供了 `icon` 插槽或处于 `loading` 状态时，按钮会自动使用正方形布局：宽度等于高度，左右内边距为 0；直接把图标放在默认插槽中不会触发图标按钮布局。

图标按钮需要一个无障碍名称，否则开发环境下会在控制台给出警告。用 `label` 可以同时提供无障碍名称和悬停提示，也可以改用 `aria-label` 或 `aria-labelledby`。

```vue preview
<script lang="ts" setup>
import {
  IconAddCircle,
  IconRefreshLine,
  VButton,
  VSpace,
} from "@halo-dev/components";
</script>

<template>
  <VSpace align="center">
    <VButton color="primary">
      <template #icon>
        <IconAddCircle />
      </template>
      新建
    </VButton>
    <VButton label="新建" color="primary">
      <template #icon>
        <IconAddCircle />
      </template>
    </VButton>
    <VButton label="刷新" variant="ghost" size="sm">
      <template #icon>
        <IconRefreshLine />
      </template>
    </VButton>
    <VButton label="删除" color="danger" shape="circle">
      <template #icon>
        <IconAddCircle />
      </template>
    </VButton>
  </VSpace>
</template>
```

`label` 与 `v-tooltip` 不要同时使用，两者会绑定两个提示浮层。需要自定义提示行为时，改用 `aria-label` 提供无障碍名称，再单独使用 `v-tooltip`。

### 渲染为链接

`as` 可以把按钮渲染为其他元素或组件，例如用 `as="a"` 得到真正的链接，同时保留按钮样式。非 `button` 根元素不会渲染 `type` 属性；禁用状态改用 `aria-disabled="true"` 和 `tabindex="-1"` 表示，并阻止点击、Enter 或空格激活以及事件冒泡。加载状态同样会阻止非原生按钮的点击、键盘激活和冒泡，并保留 `aria-busy="true"` 与 `btn-loading` 样式；未禁用的链接按钮保持正常的原生导航。

```vue preview
<script lang="ts" setup>
import { VButton, VSpace } from "@halo-dev/components";
</script>

<template>
  <VSpace align="center">
    <VButton as="a" href="https://www.halo.run" target="_blank">
      在新窗口打开
    </VButton>
    <VButton as="a" href="https://www.halo.run" target="_blank" variant="ghost">
      幽灵样式链接
    </VButton>
    <VButton as="a" href="https://www.halo.run" target="_blank" disabled>
      禁用状态
    </VButton>
  </VSpace>
</template>
```

### 块级按钮

```vue preview
<script lang="ts" setup>
import { VButton } from "@halo-dev/components";
</script>

<template>
  <VButton color="primary" block>块级按钮</VButton>
</template>
```

## Props

| 属性         | 类型                                                                                                 | 默认值      | 说明                                                                                                                                                 |
| ------------ | ---------------------------------------------------------------------------------------------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `color`      | `"primary" \| "neutral" \| "danger" \| "success" \| "warning" \| "info" \| "default" \| "secondary"` | `"neutral"` | 按钮的语义颜色，从 Halo 2.28.0 开始支持；`default` 和 `secondary` 为兼容值，颜色映射为 `neutral` 并输出废弃警告，默认变体分别为 `outline` 和 `solid` |
| `variant`    | `"solid" \| "outline" \| "soft" \| "ghost"`                                                          | 按颜色决定  | 按钮的视觉重量，从 Halo 2.28.0 开始支持；未设置时 `neutral` 和 `default` 为 `outline`，其余为 `solid`                                                |
| `shape`      | `"default" \| "circle" \| "round"`                                                                   | `"default"` | 按钮形状，从 Halo 2.28.0 开始支持                                                                                                                    |
| `size`       | `"xs" \| "sm" \| "md" \| "lg" \| "xl"`                                                               | `"md"`      | 按钮尺寸                                                                                                                                             |
| `label`      | `string`                                                                                             | `undefined` | 无障碍名称，同时作为悬停提示，从 Halo 2.28.0 开始支持                                                                                                |
| `as`         | `string \| Component`                                                                                | `"button"`  | 根元素或组件，例如 `"a"`，从 Halo 2.28.0 开始支持                                                                                                    |
| `nativeType` | `"button" \| "submit" \| "reset"`                                                                    | `"button"`  | 原生 `<button>` 的 `type` 属性，仅在 `as="button"` 时生效，从 Halo 2.28.0 开始支持                                                                   |
| `block`      | `boolean`                                                                                            | `false`     | 是否占满父容器宽度                                                                                                                                   |
| `disabled`   | `boolean`                                                                                            | `false`     | 是否禁用；非 `button` 根元素上表现为 `aria-disabled="true"` 和 `tabindex="-1"`，并阻止点击、Enter 或空格激活及事件冒泡                               |
| `loading`    | `boolean`                                                                                            | `false`     | 是否显示加载状态，加载时不可点击；非 `button` 根元素同样阻止点击、Enter 或空格激活及事件冒泡                                                         |
| `route`      | `RouteLocationRaw`                                                                                   | `undefined` | 点击后跳转的路由，使用 Halo Console 的 `vue-router` 实例，仅对原生按钮生效；跳转后仍会触发一次 `click`                                               |
| `type`       | `"default" \| "primary" \| "secondary" \| "danger"`                                                  | `undefined` | 已废弃，仅作为 `color` 的旧别名；同时传入时 `color` 优先，`default` 和 `secondary` 映射为 `neutral`。计划在 2.31 移除                                |
| `circle`     | `boolean`                                                                                            | `false`     | 已废弃，请使用 `shape="circle"`；为 `true` 时优先于 `shape`                                                                                          |
| `ghost`      | `boolean`                                                                                            | `false`     | 已废弃，请使用 `variant="ghost"`；为 `true` 时优先于 `variant`                                                                                       |

## Emits

| 事件    | 参数         | 说明                                                                                    |
| ------- | ------------ | --------------------------------------------------------------------------------------- |
| `click` | `MouseEvent` | 点击按钮时触发，从 Halo 2.28.0 开始传递原生鼠标事件；`disabled` 或 `loading` 时不会触发 |

## Slots

| 插槽      | 说明                                                                      |
| --------- | ------------------------------------------------------------------------- |
| `default` | 按钮内容；没有内容且提供 `icon` 插槽或处于 `loading` 时按钮按图标按钮布局 |
| `icon`    | 按钮图标，显示在内容左侧；没有默认插槽内容时按钮按正方形布局              |
