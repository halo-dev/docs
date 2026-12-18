---
title: VListToolbar 列表工具栏
description: 使用 VListToolbar 在 Halo 插件中构建列表页顶部工具栏，把全选、搜索、批量操作、筛选和刷新放在同一行
---

列表工具栏把列表页顶部的操作放在同一行：左侧是全选，中间是搜索或选中后的批量操作，右侧是筛选和刷新。宽度不足时批量操作收进菜单，筛选收进统一筛选面板。批量操作也可以改为显示在悬浮的[批量操作栏](./action-bar.md)中。

**引入版本**：2.28.0

## 引入

```ts
import { VListToolbar, type ListToolbarAction } from "@halo-dev/components";
```

## 示例

```vue preview
<script lang="ts" setup>
import {
  VListToolbar,
  VFilterDropdown,
  type ListToolbarAction,
} from "@halo-dev/components";
import { ref } from "vue";

const keyword = ref("");
const status = ref<string>();
const selectedCount = ref(0);

const lastAction = ref("");

const batchActions: ListToolbarAction[] = [
  {
    label: "删除",
    color: "danger",
    onClick: () => (lastAction.value = "删除"),
  },
  { label: "设为已发布", onClick: () => (lastAction.value = "发布") },
];

function handleSelectAll(checked: boolean) {
  selectedCount.value = checked ? 3 : 0;
}
</script>

<template>
  <div class="space-y-3">
    <VListToolbar
      selectable
      :selected-count="selectedCount"
      :item-count="3"
      :batch-actions="batchActions"
      @select-all-change="handleSelectAll"
    >
      <template #search>
        <input
          v-model="keyword"
          placeholder="搜索"
          class="rounded-base border border-input border-solid px-2 py-1 text-sm"
        />
      </template>
      <template #filters>
        <VFilterDropdown
          v-model="status"
          label="状态"
          :options="[
            { label: '已发布', value: 'published' },
            { label: '草稿', value: 'draft' },
          ]"
        />
      </template>
    </VListToolbar>
    <p class="text-sm text-foreground-muted">
      最近的操作：{{ lastAction || "无" }}
    </p>
  </div>
</template>
```

选中条目后，中间区域由搜索替换为批量操作：在 `xl`（1280px）及以上宽度依次显示为按钮，更窄时收进该区域内的「更多操作」菜单，菜单向触发按钮右侧对齐。`batchActions` 中 `color` 为 `danger` 的操作在菜单中显示为危险样式。

### 悬浮批量操作栏

把 `batchActionsPlacement` 设为 `action-bar` 后，选中条目时工具栏不再用批量操作替换搜索区域，而是保留搜索和筛选，并在页面底部显示一个[批量操作栏](./action-bar.md)。操作栏显示选中数量和全选切换，点击关闭按钮或按 `Escape` 时触发 `clear-selection`，调用方应同时清空选择：

```vue preview
<script lang="ts" setup>
import { VListToolbar, type ListToolbarAction } from "@halo-dev/components";
import { computed, ref } from "vue";

const items = [
  { id: "1", title: "第一篇文档" },
  { id: "2", title: "第二篇文档" },
  { id: "3", title: "第三篇文档" },
];
const selectedIds = ref<string[]>([]);
const selectedCount = computed(() => selectedIds.value.length);
const keyword = ref("");
const lastAction = ref("");

const batchActions: ListToolbarAction[] = [
  {
    label: "删除",
    color: "danger",
    onClick: () => (lastAction.value = "删除"),
  },
  { label: "设为已发布", onClick: () => (lastAction.value = "发布") },
];

function toggleItem(id: string) {
  selectedIds.value = selectedIds.value.includes(id)
    ? selectedIds.value.filter((item) => item !== id)
    : [...selectedIds.value, id];
}

function handleSelectAll(checked: boolean) {
  selectedIds.value = checked ? items.map((item) => item.id) : [];
}
</script>

<template>
  <div class="space-y-3">
    <VListToolbar
      selectable
      :selected-count="selectedCount"
      :item-count="items.length"
      batch-actions-placement="action-bar"
      :batch-actions="batchActions"
      @select-all-change="handleSelectAll"
      @clear-selection="selectedIds = []"
    >
      <template #search>
        <input
          v-model="keyword"
          placeholder="搜索"
          class="rounded-base border border-input border-solid px-2 py-1 text-sm"
        />
      </template>
    </VListToolbar>
    <div class="space-y-2">
      <label
        v-for="item in items"
        :key="item.id"
        class="flex cursor-pointer items-center gap-2 text-sm"
      >
        <input
          type="checkbox"
          :checked="selectedIds.includes(item.id)"
          @change="toggleItem(item.id)"
        />
        {{ item.title }}
      </label>
    </div>
    <p class="text-sm text-foreground-muted">
      最近的操作：{{ lastAction || "无" }}
    </p>
  </div>
</template>
```

列表渲染在弹窗内时，用 `actionBarTeleportTo` 把操作栏挂载到弹窗内容（例如 `".modal-content"`），使操作栏保持在该弹窗的焦点范围内。

`filters` 插槽中的内容会放进工具栏内部的 [VFilterBar](./filter-bar.md)，因此筛选下拉会自动获得紧凑样式、窄屏收纳和一键清除。筛选被清除时触发 `clear-filters` 事件。

| 插槽           | 参数                                    | 说明                             |
| -------------- | --------------------------------------- | -------------------------------- |
| `selection`    | `checked`、`indeterminate`、`selectAll` | 替换默认的全选复选框             |
| `search`       | -                                       | 搜索框，未选中任何条目时显示     |
| `batchActions` | -                                       | 自定义批量操作区域               |
| `filters`      | -                                       | 筛选控件，由内部的筛选栏管理     |
| `actions`      | -                                       | 右侧操作区域，替换内置的刷新按钮 |

## Props

| 属性                    | 类型                       | 默认值      | 说明                                                   |
| ----------------------- | -------------------------- | ----------- | ------------------------------------------------------ |
| `selectable`            | `boolean`                  | `false`     | 是否显示全选复选框                                     |
| `selectedCount`         | `number`                   | `0`         | 已选中的条目数量，用于推导全选和半选状态               |
| `itemCount`             | `number`                   | `0`         | 当前可选择的条目总数                                   |
| `refreshable`           | `boolean`                  | `true`      | 是否显示内置刷新按钮，提供 `actions` 插槽时忽略        |
| `refreshing`            | `boolean`                  | `false`     | 是否正在刷新，刷新按钮的图标会旋转                     |
| `batchActions`          | `ListToolbarAction[]`      | `[]`        | 批量操作，提供 `batchActions` 插槽时忽略               |
| `batchActionsPlacement` | `"inline" \| "action-bar"` | `"inline"`  | 批量操作显示在工具栏内，还是显示在悬浮的批量操作栏     |
| `actionBarTeleportTo`   | `string \| HTMLElement`    | `"body"`    | 批量操作栏的 Teleport 目标，列表在弹窗内时指向弹窗内容 |
| `filterCollapsible`     | `boolean`                  | `true`      | 窄屏时是否把筛选收进统一筛选面板                       |
| `filterLabel`           | `string`                   | `undefined` | 统一筛选面板的标题                                     |
| `filterPanelWidth`      | `string`                   | `undefined` | 统一筛选面板的宽度                                     |
| `selectAllLabel`        | `string`                   | `undefined` | 全选复选框的无障碍标签，未设置时使用组件库内置文案     |
| `refreshLabel`          | `string`                   | `undefined` | 刷新按钮的无障碍标签，未设置时使用组件库内置文案       |

## 事件

| 事件                | 参数               | 说明                                                 |
| ------------------- | ------------------ | ---------------------------------------------------- |
| `select-all-change` | `checked: boolean` | 全选复选框变化时触发                                 |
| `refresh`           | -                  | 点击内置刷新按钮时触发                               |
| `clear-filters`     | -                  | 点击筛选栏的清除按钮时触发                           |
| `clear-selection`   | -                  | 关闭批量操作栏或按 `Escape` 时触发，调用方应清空选择 |

## 类型

| 类型                | 定义                                                                                                     |
| ------------------- | -------------------------------------------------------------------------------------------------------- |
| `ListToolbarAction` | `{ label: string; color?: ButtonColor; variant?: ButtonVariant; icon?: Component; onClick: () => void }` |
