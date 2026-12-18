---
title: VPageShell 页面外壳
description: 使用 VPageShell 统一 Halo 插件页面的页头、内容间距与全高布局，支持常规页面、全高页面和无内边距页面
---

`VPageShell` 是页面的最外层容器，负责组合页头与内容区域，并统一页面的响应式边距和高度行为。它通常与[页头 VPageHeader](./header.md) 一起使用。

从 2.28.0 开始，`@halo-dev/components` 提供 `VPageShell`。Halo Console 和用户中心的页面已改用该组件：窗口宽度小于 768px 时页面边距为 12px，768px 及以上为 16px。

## 引入

```ts
import { VPageShell } from "@halo-dev/components";
```

## 示例

### 基础用法

把 `VPageHeader` 放进 `header` 插槽，页面内容放进默认插槽。未提供 `header` 插槽时，不会渲染页头容器。

```vue preview
<script lang="ts" setup>
import { VButton, VCard, VPageHeader, VPageShell } from "@halo-dev/components";
</script>

<template>
  <VPageShell>
    <template #header>
      <VPageHeader title="项目管理">
        <template #actions>
          <VButton size="sm" color="primary">新建项目</VButton>
        </template>
      </VPageHeader>
    </template>
    <VCard>页面内容</VCard>
  </VPageShell>
</template>
```

### 全高页面

设置 `fill` 后，页面占满外层布局提供的可用高度，页头保持固定，内容区域在剩余空间中伸缩。适用于编辑器、仪表盘设计器等需要内容自行滚动的页面。

`fill` 依赖外层布局提供有界高度：从 2.28.0 开始，Console 和用户中心的 `BasicLayout` 会为带 `v-page--fill` 的页面提供受高度限制的内容区域。插件页面注册在 Console 或用户中心的布局下时可以直接使用；放在其他容器中时，需要由外层元素给出明确高度。

```vue preview
<script lang="ts" setup>
import { VButton, VPageHeader, VPageShell } from "@halo-dev/components";
</script>

<template>
  <div class="flex h-96 flex-col overflow-hidden rounded border border-border">
    <VPageShell fill>
      <template #header>
        <VPageHeader title="文章编辑器" subtitle="全高页面">
          <template #actions>
            <VButton size="sm" color="primary">发布</VButton>
          </template>
        </VPageHeader>
      </template>
      <div
        class="flex h-full items-center justify-center rounded border border-dashed border-border-strong text-sm text-foreground-muted"
      >
        内容区域占满剩余高度
      </div>
    </VPageShell>
  </div>
</template>
```

### 无内边距

设置 `bleed` 后，内容区域不再保留页面内边距，适合画布、编辑器和需要贴边的整块内容。页头仍保留自身的左右边距，`bleed` 只影响内容区域。

```vue preview
<script lang="ts" setup>
import { VPageHeader, VPageShell } from "@halo-dev/components";
</script>

<template>
  <div class="overflow-hidden rounded border border-border">
    <VPageShell bleed>
      <template #header>
        <VPageHeader title="画布" subtitle="无内边距内容" />
      </template>
      <div
        class="flex h-56 items-center justify-center border-t border-dashed border-border-strong bg-surface-subtle text-sm text-foreground-muted"
      >
        内容区域与页面边缘对齐
      </div>
    </VPageShell>
  </div>
</template>
```

需要同时占满高度并贴边时，组合使用两个属性：

```vue preview
<script lang="ts" setup>
import { VPageHeader, VPageShell } from "@halo-dev/components";
</script>

<template>
  <div class="flex h-56 flex-col overflow-hidden rounded border border-border">
    <VPageShell fill bleed>
      <template #header>
        <VPageHeader title="全高画布" subtitle="同时使用 fill 和 bleed" />
      </template>
      <div
        class="flex h-full items-center justify-center bg-surface-subtle text-sm text-foreground-muted"
      >
        内容区域占满剩余高度并贴合边缘
      </div>
    </VPageShell>
  </div>
</template>
```

## Props

| 属性    | 类型      | 默认值  | 说明                                                                   |
| ------- | --------- | ------- | ---------------------------------------------------------------------- |
| `fill`  | `boolean` | `false` | 让页面占满外层布局提供的可用高度，外层需要有界高度，从 2.28.0 开始支持 |
| `bleed` | `boolean` | `false` | 去掉内容区域的页面内边距，页头不受影响，从 2.28.0 开始支持             |

## Slots

| 插槽      | 说明                                                   |
| --------- | ------------------------------------------------------ |
| `header`  | 页面顶部区域，通常放置 `VPageHeader`，没有内容时不渲染 |
| `default` | 页面内容                                               |

## 布局与样式

- 根元素使用 `.v-page`，`fill` 添加 `.v-page--fill`，`bleed` 添加 `.v-page--bleed`；传入的 `class` 会合并到根元素。
- 页面内边距由设计变量 `--ui-page-padding-block` 和 `--ui-page-padding-inline` 控制，默认 `0.75rem`，窗口宽度达到 768px 后为 `1rem`。页头使用其中的左右内边距，内容区域同时使用左右和上下内边距。
- `fill` 使用网格布局固定页头高度，让内容区域占满剩余空间并隐藏溢出。内容需要滚动时，在内容内部使用 `VScrollArea` 或设置自己的滚动容器。

## 无障碍

`VPageShell` 本身不添加额外的语义或标题层级，这些由放在 `header` 插槽中的 `VPageHeader` 提供。使用 `VPageHeader` 时，页面标题会渲染为 `h1`。

## 版本

`VPageShell` 从 Halo 2.28.0 开始提供。在 2.28.0 之前，插件页面直接使用 `VPageHeader` 和内容容器。
