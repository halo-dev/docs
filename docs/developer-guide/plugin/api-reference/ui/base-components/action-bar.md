---
title: VActionBar 批量操作栏
description: 使用 VActionBar 在 Halo 插件中为列表或表单提供悬浮的批量操作栏，支持选中计数、全选切换、键盘操作和弹窗内定位
---

批量操作栏是一个悬浮在页面底部的操作条，用于在选中条目后集中显示可执行的操作。它默认居中显示在内容区底部，关闭时清空选择。

**引入版本**：2.28.0

## 引入

```ts
import { VActionBar } from "@halo-dev/components";
```

## 示例

```vue
<script lang="ts" setup>
import { VActionBar, VButton } from "@halo-dev/components";
import { ref } from "vue";

const selected = ref<string[]>([]);
</script>

<template>
  <VActionBar
    :open="selected.length > 0"
    :count="selected.length"
    @close="selected = []"
  >
    <VButton color="primary" variant="soft">发布</VButton>
    <VButton color="danger" variant="ghost">删除</VButton>
  </VActionBar>
</template>
```

默认插槽放置操作按钮，操作栏会监听 `Escape` 键并在按下时触发 `close`；在输入框、文本域或下拉框中输入时不会触发。左、右方向键和 `Home`、`End` 键可以在操作按钮之间移动焦点。

### 选中计数与全选

传入 `count` 后，操作栏左侧显示选中数量；同时传入 `allSelected` 时，左侧会出现一个在全选与取消全选之间切换的按钮，点击触发 `toggle-select-all`，由调用方更新选择状态：

```vue
<template>
  <VActionBar
    :open="selected.length > 0"
    :count="selected.length"
    :all-selected="selected.length === items.length"
    @close="selected = []"
    @toggle-select-all="toggleSelectAll"
  >
    <VButton color="danger" variant="ghost">删除</VButton>
  </VActionBar>
</template>
```

不传 `count` 时没有选中数量，适合表单等非列表场景，此时可以用 `summary` 插槽显示提示文字：

```vue
<template>
  <VActionBar :open="dirty" aria-label="未保存的修改" @close="discard">
    <template #summary>有未保存的修改</template>
    <VButton color="primary" variant="soft">保存</VButton>
  </VActionBar>
</template>
```

### 在弹窗中使用

操作栏默认挂载到 `body`，并会在有弹窗、抽屉或菜单打开时隐藏，避免遮挡。列表位于弹窗内时，把 `teleportTo` 指向弹窗内容（例如 `".modal-content"`），操作栏就会渲染在弹窗内部，并保持在该弹窗的焦点范围内；此时 `contained` 默认为 `true`，操作栏相对于弹窗定位而不是视口。

```vue
<template>
  <VModal :visible="visible" @close="visible = false">
    <VActionBar
      :open="selected.length > 0"
      :count="selected.length"
      teleport-to=".modal-content"
      @close="selected = []"
    >
      <VButton color="danger" variant="ghost">删除</VButton>
    </VActionBar>
  </VModal>
</template>
```

## Props

| 属性          | 类型                    | 默认值      | 说明                                                                                 |
| ------------- | ----------------------- | ----------- | ------------------------------------------------------------------------------------ |
| `open`        | `boolean`               | `false`     | 是否显示操作栏，通常由列表的选择状态驱动                                             |
| `count`       | `number`                | `undefined` | 选中数量，显示在左侧；不传时没有选中计数                                             |
| `allSelected` | `boolean`               | `undefined` | 当前视图的条目是否已全部选中；传入后显示全选切换按钮                                 |
| `hideOnModal` | `boolean`               | `true`      | 有弹窗打开时是否隐藏操作栏；列表本身在弹窗内时设为 `false`，或改用 `teleportTo` 定位 |
| `contained`   | `boolean`               | `undefined` | 相对 Teleport 容器定位而不是视口；`teleportTo` 不是 `"body"` 时默认为 `true`         |
| `teleportTo`  | `string \| HTMLElement` | `"body"`    | 操作栏的 Teleport 目标；列表在弹窗内时指向弹窗内容，使操作栏留在弹窗的焦点范围内     |
| `aria-label`  | `string`                | `undefined` | 操作栏的无障碍名称，未设置时使用组件库内置文案                                       |
| `closeLabel`  | `string`                | `undefined` | 关闭按钮的无障碍名称，未设置时使用组件库内置文案                                     |

## 事件

| 事件                | 参数 | 说明                                                          |
| ------------------- | ---- | ------------------------------------------------------------- |
| `close`             | -    | 点击关闭按钮或按 `Escape` 时触发，调用方应同时清空选择        |
| `toggle-select-all` | -    | 点击全选切换按钮时触发，调用方根据 `allSelected` 更新选择状态 |

## 插槽

| 插槽      | 参数 | 说明                                                                   |
| --------- | ---- | ---------------------------------------------------------------------- |
| `default` | -    | 操作按钮，建议使用 `VButton`，并配合 `variant` 和 `color` 区分操作语义 |
| `summary` | -    | 替换左侧的选中计数区域，可显示自定义提示文字                           |

窄屏时操作栏变为两列按钮的卡片布局，按钮占满整行；宽屏时显示为单行的悬浮胶囊，关闭按钮上显示 `Esc` 提示。
