---
title: PluginDetailModal
description: 使用 PluginDetailModal 在当前操作流程中打开指定插件的详情与设置弹窗，通过 plugin.yaml 中的插件名称定位内容并处理关闭事件
---

此组件仅在 Console 中提供，可以在 UI 部分的任意组件中打开插件的详情和设置弹窗，可以用于实现在不打断正常操作流程的情况下让用户查看和修改插件的详细信息。

## 使用方式

```vue
<script lang="ts" setup>
import { VButton } from "@halo-dev/components";
import { ref } from "vue";

const modalVisible = ref(false);

function onPluginDetailModalClose() {
  modalVisible.value = false;
}
</script>

<template>
  <VButton @click="modalVisible = true">查看插件详情</VButton>
  <PluginDetailModal
    v-if="modalVisible"
    @close="onPluginDetailModalClose"
    name="starter"
  />
</template>
```

## Props

| 属性名 | 类型   | 默认值   | 描述                                          |
| ------ | ------ | -------- | --------------------------------------------- |
| `name` | string | 无，必填 | 插件名称，即 plugin.yaml 中的 `metadata.name` |
