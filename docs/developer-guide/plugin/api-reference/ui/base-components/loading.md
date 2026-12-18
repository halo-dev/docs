---
title: VLoading 加载中
description: 使用 VLoading 在 Halo 插件中展示加载动画，提示内容正在加载
---

`VLoading` 显示一个居中的加载动画，用于数据加载中的占位。

## 引入

```ts
import { VLoading } from "@halo-dev/components";
```

## 示例

### 基础用法

```vue preview
<script lang="ts" setup>
import { VLoading } from "@halo-dev/components";
</script>

<template>
  <VLoading />
</template>
```

### 在容器中使用

```vue preview
<script lang="ts" setup>
import { VLoading } from "@halo-dev/components";
</script>

<template>
  <div
    class="flex h-40 items-center justify-center rounded-base bg-surface-subtle"
  >
    <VLoading />
  </div>
</template>
```

## 无障碍

`VLoading` 的根元素默认使用 `role="status"` 和 `aria-live="polite"`，并通过 `aria-label` 提供读屏名称；未传入 `label` 或传入空字符串时，使用内置的本地化「加载中」文案。内部的旋转图标带有 `aria-hidden="true"`，不会重复播报。

从 2.28.0 开始支持以下属性：

| 属性    | 类型                                      | 默认值             | 说明                                                                                                                     |
| ------- | ----------------------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `label` | `string`                                  | 内置本地化加载文案 | 加载状态的无障碍名称，从 2.28.0 开始支持                                                                                 |
| `role`  | `"status" \| "alert" \| "none" \| string` | `"status"`         | 无障碍角色；设为 `none` 或 `presentation` 时视为纯装饰，不输出 `aria-label` 并默认关闭播报，从 2.28.0 开始支持           |
| `live`  | `"assertive" \| "polite" \| "off"`        | 按 `role` 决定     | 读屏播报的紧急程度：`alert` 默认 `assertive`，`none` 和 `presentation` 默认 `off`，其余默认 `polite`，从 2.28.0 开始支持 |

`VLoading` 没有事件、插槽和尺寸属性，旋转图标固定为 20px。
