---
title: AnnotationsForm
description: 使用 AnnotationsForm 根据自定义模型的 group 和 kind 自动渲染元数据表单，提交并校验自定义注解与规范表单数据后合并结果
---

此组件用于提供统一的 [Annotations 表单](../../../../annotations-form.md)，可以根据 `group` 和 `kind` 属性自动渲染对应的表单项。

自 2.28.0 起，自定义注解使用 `array` 组件的折叠面板模式就地编辑，`handleSubmit()` 为异步方法：它会等待内置表单与自定义注解表单提交完成，并先提交尚未保存的注解条目，因此调用方需要 `await`，不再需要额外等待 `nextTick`。

## 使用示例

```vue
<script lang="ts" setup>
import { VButton } from "@halo-dev/components";
import { ref } from "vue";

const annotationsFormRef = ref();
const currentAnnotations = ref();

async function handleSubmit() {
  await annotationsFormRef.value?.handleSubmit();

  const { customAnnotations, annotations, customFormInvalid, specFormInvalid } =
    annotationsFormRef.value || {};

  // 表单验证不通过
  if (customFormInvalid || specFormInvalid) {
    return;
  }

  // 合并自定义数据和表单提供的数据
  const newAnnotations = {
    ...annotations,
    ...customAnnotations,
  };
}
</script>

<template>
  <AnnotationsForm
    ref="annotationsFormRef"
    :value="currentAnnotations"
    kind="Post"
    group="content.halo.run"
  />

  <VButton @click="handleSubmit">提交</VButton>
</template>
```

## Props

| 属性名     | 类型                                | 默认值      | 描述                                                                       |
| ---------- | ----------------------------------- | ----------- | -------------------------------------------------------------------------- |
| `group`    | string                              | 无，必填    | 定义组件所属的分组。                                                       |
| `kind`     | string                              | 无，必填    | 定义组件的种类。                                                           |
| `value`    | `{ [key: string]: string } \| null` | `null`      | 可选，已有注解的键值对；不传时使用空对象。                                 |
| `formData` | `unknown`                           | `undefined` | 可选，传给注解表单 schema 的上下文数据（作为 `FormKitSchema` 的 `data`）。 |
