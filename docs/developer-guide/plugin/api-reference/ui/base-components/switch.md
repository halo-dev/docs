---
title: VSwitch 开关
description: 使用 VSwitch 在 Halo 插件中实现布尔值切换，支持禁用和加载状态
---

`VSwitch` 用于在两个互斥状态之间切换，例如开启/关闭某个功能。

从 2.28.0 开始，`VSwitch` 新增 `name` 和 `required` 属性，可以将开关状态提交到所属的原生表单。

## 引入

```ts
import { VSwitch } from "@halo-dev/components";
```

## 示例

### 基础用法

```vue preview
<script lang="ts" setup>
import { ref } from "vue";
import { VSwitch } from "@halo-dev/components";

const enabled = ref(false);
</script>

<template>
  <div class="flex items-center gap-3">
    <VSwitch v-model="enabled" />
    <span class="text-sm text-foreground-muted">
      {{ enabled ? "已开启" : "已关闭" }}
    </span>
  </div>
</template>
```

### 禁用状态

```vue preview
<script lang="ts" setup>
import { ref } from "vue";
import { VSwitch, VSpace } from "@halo-dev/components";

const enabled = ref(true);
</script>

<template>
  <VSpace>
    <VSwitch v-model="enabled" disabled />
    <VSwitch :model-value="false" disabled />
  </VSpace>
</template>
```

### 加载状态

```vue preview
<script lang="ts" setup>
import { ref } from "vue";
import { VSwitch } from "@halo-dev/components";

const enabled = ref(true);
</script>

<template>
  <VSwitch v-model="enabled" loading />
</template>
```

### 监听变化

```vue preview
<script lang="ts" setup>
import { ref } from "vue";
import { Toast, VSwitch } from "@halo-dev/components";

const enabled = ref(false);

function handleChange(value: boolean) {
  Toast.success(value ? "已开启" : "已关闭");
}
</script>

<template>
  <VSwitch v-model="enabled" @change="handleChange" />
</template>
```

### 参与原生表单

设置 `name` 后，开关会渲染一个隐藏的复选框输入，值随所属表单一起提交：

```vue preview
<script lang="ts" setup>
import { ref } from "vue";
import { Toast, VButton, VSwitch } from "@halo-dev/components";

const form = ref<HTMLFormElement>();
const enabled = ref(true);

function readFormData() {
  if (!form.value) {
    return;
  }

  const value = new FormData(form.value).get("enabled") ?? "未提交";
  Toast.success(`enabled: ${value}`);
}
</script>

<template>
  <form ref="form" class="flex items-center gap-3">
    <VSwitch v-model="enabled" name="enabled" label="启用功能" />
    <VButton @click="readFormData">读取表单数据</VButton>
  </form>
</template>
```

## Props

| 属性            | 类型                | 默认值      | 说明                                                 |
| --------------- | ------------------- | ----------- | ---------------------------------------------------- |
| `modelValue`    | `boolean`           | `false`     | 是否开启，支持 `v-model`                             |
| `disabled`      | `boolean`           | `false`     | 是否禁用                                             |
| `loading`       | `boolean`           | `false`     | 是否显示加载状态，加载时不可操作                     |
| `label`         | `string`            | `undefined` | 开关旁的文本，点击可切换；使用 `#label` 插槽时忽略   |
| `labelPosition` | `"left" \| "right"` | `"right"`   | 文本在开关的哪一侧                                   |
| `name`          | `string`            | `undefined` | 提交到所属原生表单的字段名，从 2.28.0 开始支持       |
| `required`      | `boolean`           | `false`     | 是否必须开启才能提交所属原生表单，从 2.28.0 开始支持 |

## Emits

| 事件                | 参数      | 说明               |
| ------------------- | --------- | ------------------ |
| `update:modelValue` | `boolean` | 开关状态变化时触发 |
| `change`            | `boolean` | 开关状态变化时触发 |

## Slots

| 插槽    | 说明                                             |
| ------- | ------------------------------------------------ |
| `label` | 自定义开关旁的文字，会替换 `label` 属性          |
| `icon`  | 自定义开关圆点中的图标，加载状态下仍显示加载动画 |
