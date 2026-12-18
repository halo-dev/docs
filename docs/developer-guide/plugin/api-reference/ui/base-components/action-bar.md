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

操作栏默认挂载到 `body`，并会在有弹窗、抽屉或菜单打开时隐藏，避免遮挡。列表位于弹窗内时，把 `teleportTo` 指向弹窗内容（例如 `".modal-content"`），操作栏就会渲染在弹窗内部，并保持在该弹窗的焦点范围内；此时 `contained` 默认为 `true`，操作栏相对于弹窗定位而不是视口。`VModal` 内容自带 `.modal-content` 和 `data-halo-overlay="modal"` 标记，操作栏在弹窗内部可以正常处理 Escape，不会把所在弹窗误判为阻挡浮层。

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

### Escape 与浮层优先级

`VActionBar` 只在没有其他浮层占用 Escape 时触发 `close`。`VPopover`、`VDropdown`、`VModal`、`VDialog`、`VDrawer` 以及 Console 命令面板会在内容元素上提供 `data-halo-overlay` 标记（取值分别为 `popover`、`dropdown`、`modal`、`dialog`、`drawer`），打开时带有 `data-state="open"`。操作栏会识别这些标记，同时兼容 Reka UI 的 `role="dialog"`/`"alertdialog"`、旧的 `.dialog-content`、`.drawer-panel`、`[data-testid="command-palette"]`、`[role="menu"][data-state="open"]` 以及 `aria-expanded="true"`。

除 `data-halo-overlay="modal"` 外，任意标记为打开的浮层都会阻止操作栏处理 Escape，避免一次按键同时关闭浮层和操作栏。`modal` 标记按容器弹窗处理：普通挂载到 `body` 的操作栏仍受 `hideOnModal` 控制，挂载在弹窗内部的操作栏则可以处理 Escape，但有其他弹窗叠在上面时仍会让出按键。未标记的第三方对话框即使使用 `role="dialog"`，也默认作为阻挡浮层处理。

如果列表位于第三方 Reka UI Dialog 中，并希望其中的操作栏自行处理 Escape，给该对话框的 `DialogContent` 加上 `data-halo-overlay="modal"`（或使用 `.modal-content` 类），操作栏就会把它当作所在弹窗容器；不标记时按 Escape 会保持阻挡，由对话框自己处理。

```vue
<template>
  <DialogContent data-halo-overlay="modal">
    <!-- 列表与 teleport 到这里的 VActionBar -->
  </DialogContent>
</template>
```

## Props

| 属性          | 类型                    | 默认值      | 说明                                                                                                                                                         |
| ------------- | ----------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `open`        | `boolean`               | `false`     | 是否显示操作栏，通常由列表的选择状态驱动                                                                                                                     |
| `count`       | `number`                | `undefined` | 选中数量，显示在左侧；不传时没有选中计数                                                                                                                     |
| `allSelected` | `boolean`               | `undefined` | 当前视图的条目是否已全部选中；传入后显示全选切换按钮                                                                                                         |
| `hideOnModal` | `boolean`               | `true`      | 有弹窗打开时是否隐藏操作栏；列表本身在弹窗内时设为 `false`，或改用 `teleportTo` 定位                                                                         |
| `contained`   | `boolean`               | `undefined` | 相对 Teleport 容器定位而不是视口；`teleportTo` 不是 `"body"` 时默认为 `true`                                                                                 |
| `teleportTo`  | `string \| HTMLElement` | `"body"`    | 操作栏的 Teleport 目标；列表在弹窗内时指向弹窗内容，使操作栏留在弹窗的焦点范围内。第三方 Reka Dialog 需同时给 `DialogContent` 加 `data-halo-overlay="modal"` |
| `aria-label`  | `string`                | `undefined` | 操作栏的无障碍名称，未设置时使用组件库内置文案                                                                                                               |
| `closeLabel`  | `string`                | `undefined` | 关闭按钮的无障碍名称，未设置时使用组件库内置文案                                                                                                             |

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
