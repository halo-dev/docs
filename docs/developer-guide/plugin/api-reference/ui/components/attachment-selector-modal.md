---
title: AttachmentSelectorModal
description: 在 Halo Console 中使用 AttachmentSelectorModal 打开附件选择器，限制可接受的文件类型与选择数量，并通过 v-if 与 close、select 事件管理挂载和选择结果
---

此组件用于调出附件选择器，以供用户选择附件。

:::info 支持 Console 与用户中心
此组件在 Console 和用户中心中均已全局注册。
:::

组件挂载后立即显示，没有 `visible` prop，也不支持 `v-model:visible`。父组件应使用 `v-if` 控制挂载，并在 `close` 事件中卸载。

## 使用示例

```vue
<script lang="ts" setup>
import { VButton } from "@halo-dev/components";
import type { AttachmentLike } from "@halo-dev/ui-shared";
import { ref } from "vue";

const visible = ref(false);

function onAttachmentSelect(attachments: AttachmentLike[]) {
  console.log(attachments);
  visible.value = false;
}
</script>

<template>
  <VButton @click="visible = true">选择附件</VButton>

  <AttachmentSelectorModal
    v-if="visible"
    :accepts="['image/*']"
    :min="1"
    :max="5"
    @close="visible = false"
    @select="onAttachmentSelect"
  />
</template>
```

## Props

| 属性名    | 类型     | 默认值          | 描述                         |
| --------- | -------- | --------------- | ---------------------------- |
| `accepts` | string[] | `() => ["*/*"]` | 可选，定义可接受的文件类型。 |
| `min`     | number   | undefined       | 可选，定义最小选择数量。     |
| `max`     | number   | undefined       | 可选，定义最大选择数量。     |

## Emits

| 事件名称 | 参数                                                 | 描述                   |
| -------- | ---------------------------------------------------- | ---------------------- |
| `close`  | 无                                                   | 当弹框关闭时触发。     |
| `select` | `attachments`: AttachmentLike[] 类型，表示附件数组。 | 当选择确定按钮时触发。 |
