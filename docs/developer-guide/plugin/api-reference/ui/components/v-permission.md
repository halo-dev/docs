---
title: v-permission
description: 使用 v-permission 指令为单个界面元素声明所需权限列表，根据当前用户的 UI 权限自动控制按钮或其他操作元素的显示与隐藏
---

与 [HasPermission](./has-permission.md) 组件一样用于根据权限控制元素的显示与隐藏，但两者的默认匹配方式不同：`v-permission` 默认要求具备数组中的全部权限，添加 `.any` 修饰符后改为具备任意一项即可；`HasPermission` 的 `any` 默认为 `true`，即默认只要具备任意一项权限即可。没有权限时，指令会把元素从 DOM 中移除。

## 使用方式

```vue
<script lang="ts" setup>
import { VButton } from "@halo-dev/components";
</script>

<template>
  <VButton color="danger" v-permission="['system:posts:manage']">
    删除
  </VButton>
</template>
```
