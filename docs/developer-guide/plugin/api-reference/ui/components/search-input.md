---
title: SearchInput
description: 使用 SearchInput 为 Halo 插件页面提供关键词搜索输入框，通过 v-model 绑定查询文本，默认在按下回车或清除时更新，并可通过 sync 开启实时同步
---

此组件适用于关键词搜索场景。默认情况下，输入过程中不会更新绑定值，只有按下回车或点击清除按钮时才会触发 `update:modelValue`，从而减少无效请求；将 `sync` 设为 `true` 后，输入过程中也会同步更新。

## 使用方式

```vue
<script lang="ts" setup>
import { ref } from "vue";

const keyword = ref("");
</script>

<template>
  <SearchInput v-model="keyword" placeholder="请输入关键字" />
</template>
```

## Props

| 属性名        | 类型    | 默认值    | 描述                                                                        |
| ------------- | ------- | --------- | --------------------------------------------------------------------------- |
| `placeholder` | string  | undefined | 可选，用于指定输入字段的占位符文本；未设置时使用 Console 内置搜索占位文案。 |
| `modelValue`  | string  | 无，必填  | 用于绑定输入字段的值，支持 `v-model`。                                      |
| `sync`        | boolean | `false`   | 输入过程中是否实时触发 `update:modelValue`。                                |

## Emits

| 事件名称            | 参数                                    | 描述                                               |
| ------------------- | --------------------------------------- | -------------------------------------------------- |
| `update:modelValue` | `modelValue`: string 类型，表示模型值。 | 按下回车、点击清除按钮或开启 `sync` 后输入时触发。 |
