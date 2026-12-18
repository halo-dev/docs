---
title: VMenu 菜单
description: 使用 VMenu、VMenuItem 和 VMenuLabel 在 Halo 插件中构建多级垂直导航菜单
---

`VMenu` 用于构建垂直导航菜单，支持多级子菜单、图标和选中状态。

## 引入

```ts
import { VMenu, VMenuItem, VMenuLabel } from "@halo-dev/components";
```

## 示例

### 基础用法

```vue preview
<script lang="ts" setup>
import { ref } from "vue";
import { VMenu, VMenuItem } from "@halo-dev/components";

const activeId = ref("dashboard");
</script>

<template>
  <VMenu>
    <VMenuItem
      id="dashboard"
      title="概览"
      :active="activeId === 'dashboard'"
      @select="activeId = 'dashboard'"
    />
    <VMenuItem
      id="posts"
      title="文章"
      :active="activeId === 'posts'"
      @select="activeId = 'posts'"
    />
    <VMenuItem
      id="pages"
      title="页面"
      :active="activeId === 'pages'"
      @select="activeId = 'pages'"
    />
  </VMenu>
</template>
```

### 带图标

```vue preview
<script lang="ts" setup>
import {
  IconDashboard,
  IconPages,
  IconSettings,
  VMenu,
  VMenuItem,
} from "@halo-dev/components";
</script>

<template>
  <VMenu>
    <VMenuItem id="dashboard" title="概览" active>
      <template #icon>
        <IconDashboard />
      </template>
    </VMenuItem>
    <VMenuItem id="content" title="内容">
      <template #icon>
        <IconPages />
      </template>
    </VMenuItem>
    <VMenuItem id="settings" title="设置">
      <template #icon>
        <IconSettings />
      </template>
    </VMenuItem>
  </VMenu>
</template>
```

### 多级菜单

默认插槽中的 `VMenuItem` 会作为子菜单渲染。

```vue preview
<script lang="ts" setup>
import { VMenu, VMenuItem } from "@halo-dev/components";
</script>

<template>
  <VMenu :open-ids="['content']">
    <VMenuItem id="content" title="内容管理">
      <VMenuItem id="posts" title="文章" />
      <VMenuItem id="pages" title="页面" />
      <VMenuItem id="categories" title="分类" />
    </VMenuItem>
    <VMenuItem id="settings" title="设置" />
  </VMenu>
</template>
```

### 父菜单点击行为

带有子菜单的 `VMenuItem`（父菜单项）在子菜单项处于选中状态时点击，会选中父菜单项并保持子菜单展开；直接点击当前已选中的父菜单项时，则切换子菜单的展开状态。将 `navigable` 设为 `false` 后，带子菜单的父项只会切换子菜单的展开状态，不会触发 `select` 事件；没有子菜单的叶子项仍然会触发 `select`。

设置 `manualExpand` 后，`openIds` 中包含该项时不再自动展开，用户需要点击展开箭头或按 `→` 手动展开。如果 `openIds` 中某项以 `${id}/` 开头，表示存在活动后代，父项无论是否设置 `manualExpand` 都会自动展开，并让祖先项认为存在活动子项。

### 分组标签

```vue preview
<script lang="ts" setup>
import { VMenu, VMenuItem, VMenuLabel } from "@halo-dev/components";
</script>

<template>
  <VMenu>
    <VMenuLabel>内容</VMenuLabel>
    <VMenuItem id="posts" title="文章" />
    <VMenuItem id="pages" title="页面" />
    <VMenuLabel>系统</VMenuLabel>
    <VMenuItem id="settings" title="设置" />
  </VMenu>
</template>
```

## VMenu Props

| 属性        | 类型       | 默认值      | 说明                                                                                                                            |
| ----------- | ---------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `openIds`   | `string[]` | `undefined` | 展开的菜单项 ID 列表；包含某项 ID 时仅在 `manualExpand` 为 `false` 时自动展开该项，以 `${id}/` 开头的路径会作为活动后代展开父项 |
| `ariaLabel` | `string`   | `undefined` | 导航区域的无障碍名称，渲染在根元素的 `aria-label` 上                                                                            |
| `collapsed` | `boolean`  | `false`     | 是否折叠为仅显示顶部菜单项的图标，悬停、点击或按 `→` 在浮层中展开子菜单（2.28.0 新增）                                          |

## VMenuItem Props

| 属性           | 类型      | 默认值  | 说明                                                                                                                                |
| -------------- | --------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `id`           | `string`  | `""`    | 菜单项唯一标识                                                                                                                      |
| `title`        | `string`  | `""`    | 菜单项文字                                                                                                                          |
| `active`       | `boolean` | `false` | 是否为选中状态                                                                                                                      |
| `navigable`    | `boolean` | `true`  | 点击时是否触发 `select` 事件；为 `false` 时父项仅切换子菜单展开状态，叶子项仍会触发 `select`（2.28.0 新增）                         |
| `manualExpand` | `boolean` | `false` | 是否禁用 `openIds` 中自身 ID 的自动展开；为 `true` 时需要通过展开按钮或键盘 `→` 手动展开，活动后代的路径仍会自动展开（2.28.0 新增） |

## VMenuLabel Props

| 属性          | 类型      | 默认值      | 说明                                                          |
| ------------- | --------- | ----------- | ------------------------------------------------------------- |
| `id`          | `string`  | `undefined` | 可折叠标签按钮的 id                                           |
| `controls`    | `string`  | `undefined` | 关联内容区域的 id，渲染为按钮的 `aria-controls`               |
| `collapsible` | `boolean` | `false`     | 是否渲染为可折叠按钮；为 `true` 时点击按钮触发 `toggle` 事件  |
| `open`        | `boolean` | `true`      | 可折叠标签当前是否展开，决定按钮的 `aria-expanded` 和箭头方向 |

## Emits

| 组件         | 事件     | 参数     | 说明                                |
| ------------ | -------- | -------- | ----------------------------------- |
| `VMenuItem`  | `select` | `string` | 点击菜单项时触发，参数为菜单项 `id` |
| `VMenuLabel` | `toggle` | -        | 点击可折叠标签按钮时触发            |

## Slots

| 组件         | 插槽      | 说明         |
| ------------ | --------- | ------------ |
| `VMenuItem`  | `default` | 子菜单项     |
| `VMenuItem`  | `icon`    | 菜单项图标   |
| `VMenuLabel` | `default` | 分组标签内容 |
