---
title: VScrollArea 滚动区域
description: 使用 VScrollArea 在 Halo 插件中为有高度约束的内容区域提供统一的滚动条样式，支持滚动条显示策略、隐藏延迟、纵向或横向滚动、overscroll 控制与编程式滚动
---

`VScrollArea` 为内容区域提供统一的跨浏览器滚动条，基于 [Reka UI](https://reka-ui.com/docs/components/scroll-area) 的 ScrollArea 构建。它隐藏浏览器原生滚动条，改用 Halo 的滚动条样式，适合弹窗正文、侧栏、列表和固定高度的内容面板。

**引入版本**：2.28.0

## 引入

```ts
import { VScrollArea } from "@halo-dev/components";
```

从 2.28.0 开始还导出了类型 `VScrollAreaType`、`VScrollAreaOrientation` 和 `VScrollAreaClassValue`。

## 示例

### 基础用法

`VScrollArea` 需要由外部给出高度约束才能产生滚动。可以把高度类名传给根元素（例如 `h-48`、`max-h-64`），也可以通过 `viewportClass` 限制视口高度。

```vue preview
<script lang="ts" setup>
import { VScrollArea } from "@halo-dev/components";

const items = Array.from({ length: 20 }, (_, index) => `列表项 ${index + 1}`);
</script>

<template>
  <VScrollArea class="h-48 w-full rounded-base border border-border">
    <ul class="divide-y divide-border">
      <li
        v-for="item in items"
        :key="item"
        class="px-4 py-2 text-sm text-foreground-secondary"
      >
        {{ item }}
      </li>
    </ul>
  </VScrollArea>
</template>
```

### 横向滚动

默认只启用纵向滚动，横向溢出会被隐藏。需要横向滚动时设置 `orientation="horizontal"`，需要双向滚动时设置为 `both`。下面的例子同时使用 `type="always"` 让滚动条始终可见：

```vue preview
<script lang="ts" setup>
import { VScrollArea } from "@halo-dev/components";

const cards = Array.from({ length: 12 }, (_, index) => `卡片 ${index + 1}`);
</script>

<template>
  <VScrollArea
    orientation="horizontal"
    type="always"
    class="w-full rounded-base border border-border"
  >
    <div class="flex w-max gap-3 p-3">
      <div
        v-for="card in cards"
        :key="card"
        class="bg-surface-subtle text-foreground-secondary flex h-16 w-32 flex-none items-center justify-center rounded-base text-sm"
      >
        {{ card }}
      </div>
    </div>
  </VScrollArea>
</template>
```

### 滚动事件与内容内边距

`viewportClass` 作用在滚动视口上，`contentClass` 作用在内容包裹层上。滚动时会触发 `scroll` 事件并传递原生滚动事件：

```vue preview
<script lang="ts" setup>
import { ref } from "vue";
import { VScrollArea } from "@halo-dev/components";

const scrollTop = ref(0);
const items = Array.from({ length: 20 }, (_, index) => `条目 ${index + 1}`);

function handleScroll(event: Event) {
  scrollTop.value = Math.round((event.target as HTMLElement).scrollTop);
}
</script>

<template>
  <div class="space-y-2">
    <VScrollArea
      class="h-48 w-full rounded-base border border-border"
      content-class="p-4"
      @scroll="handleScroll"
    >
      <ul class="divide-y divide-border">
        <li
          v-for="item in items"
          :key="item"
          class="text-foreground-secondary py-2 text-sm"
        >
          {{ item }}
        </li>
      </ul>
    </VScrollArea>
    <p class="text-foreground-muted text-xs">当前 scrollTop：{{ scrollTop }}</p>
  </div>
</template>
```

### 编程式滚动

组件实例暴露 `viewport` 和 `scrollTo()`，可以通过模板引用控制滚动位置：

```vue preview
<script lang="ts" setup>
import { ref } from "vue";
import { VButton, VScrollArea, VSpace } from "@halo-dev/components";

const scrollArea = ref<InstanceType<typeof VScrollArea> | null>(null);
const items = Array.from({ length: 30 }, (_, index) => `条目 ${index + 1}`);
</script>

<template>
  <VSpace class="w-full" direction="column" align="start">
    <VSpace>
      <VButton
        size="sm"
        @click="scrollArea?.scrollTo({ top: 0, behavior: 'smooth' })"
      >
        回到顶部
      </VButton>
      <VButton
        size="sm"
        @click="scrollArea?.scrollTo({ top: 400, behavior: 'smooth' })"
      >
        滚动到中间
      </VButton>
    </VSpace>
    <VScrollArea
      ref="scrollArea"
      class="h-48 w-full rounded-base border border-border"
    >
      <ul class="divide-y divide-border">
        <li
          v-for="item in items"
          :key="item"
          class="text-foreground-secondary px-4 py-2 text-sm"
        >
          {{ item }}
        </li>
      </ul>
    </VScrollArea>
  </VSpace>
</template>
```

## Props

| 属性                | 类型                                                     | 默认值       | 说明                                                                |
| ------------------- | -------------------------------------------------------- | ------------ | ------------------------------------------------------------------- |
| `type`              | `"hover" \| "scroll" \| "auto" \| "always" \| "glimpse"` | `"scroll"`   | 滚动条显示策略，见下方说明                                          |
| `scrollHideDelay`   | `number`                                                 | `600`        | 滚动条隐藏前的延迟，单位毫秒，作用于 `scroll`、`hover` 和 `glimpse` |
| `orientation`       | `"vertical" \| "horizontal" \| "both"`                   | `"vertical"` | 可滚动方向；未启用的方向会隐藏溢出，需要横向滚动时必须显式设置      |
| `overscrollContain` | `boolean`                                                | `true`       | 是否阻止滚动链传递到父容器                                          |
| `viewportClass`     | `VScrollAreaClassValue`                                  | `undefined`  | 添加到滚动视口的类名，例如 `max-h-64`                               |
| `contentClass`      | `VScrollAreaClassValue`                                  | `undefined`  | 添加到内容包裹层的类名，例如 `p-4`                                  |
| `dir`               | `"ltr" \| "rtl"`                                         | `undefined`  | 阅读方向，用于决定纵向滚动条位置；不传时继承或按 LTR 处理           |

`VScrollAreaClassValue` 为 `string | string[] | Record<string, boolean>`。

`type` 的取值：

| 取值      | 说明                                                         |
| --------- | ------------------------------------------------------------ |
| `scroll`  | 滚动时显示，停止滚动 `scrollHideDelay` 后隐藏（默认）        |
| `hover`   | 指针移入时显示，移出后延迟隐藏                               |
| `auto`    | 内容在对应方向溢出时显示                                     |
| `always`  | 始终显示                                                     |
| `glimpse` | 内容溢出时，指针进入或滚动会短暂显示，随后隐藏直到下一次交互 |

## Emits

| 事件     | 参数    | 说明                               |
| -------- | ------- | ---------------------------------- |
| `scroll` | `Event` | 视口滚动时触发，参数为原生滚动事件 |

## Slots

| 插槽      | 说明                       |
| --------- | -------------------------- |
| `default` | 滚动内容，包裹在内容容器中 |

## 暴露的方法

| 成员                | 类型                                 | 说明                                                         |
| ------------------- | ------------------------------------ | ------------------------------------------------------------ |
| `viewport`          | `HTMLElement \| undefined`           | 当前滚动视口元素                                             |
| `scrollTo(options)` | `(options: ScrollToOptions) => void` | 调用视口的 `scrollTo`，支持 `top`、`left`、`behavior` 等选项 |

## 样式

- 根元素使用 `.v-scroll-area`，并通过 `overflow: hidden` 裁切内容；滚动由内部视口负责。
- 滚动条尺寸由 `--ui-scrollbar-size` 控制，默认 `10px`；滑块颜色和悬停颜色分别使用 `--ui-scrollbar-thumb`、`--ui-scrollbar-thumb-hover`，可以在插件容器内局部覆盖。
- `viewportClass` 作用在滚动视口上，适合限制最大高度；`contentClass` 作用在内容包裹层上，适合设置内边距或布局。
- 不要覆盖组件内部以 `--v-` 开头的变量。

## 无障碍

滚动视口默认带有 `tabindex="0"`，可以通过键盘聚焦并使用方向键滚动，聚焦时显示宿主的焦点环。组件只负责滚动容器，不添加额外的 `role` 或标签，请根据内容语义为内部元素提供标题或 `aria-label`。

## 版本

`VScrollArea` 从 Halo 2.28.0 开始提供。
