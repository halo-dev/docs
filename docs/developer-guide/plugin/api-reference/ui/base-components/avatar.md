---
title: VAvatar 头像
description: 使用 VAvatar 和 VAvatarGroup 在 Halo 插件界面中展示用户或应用头像，支持尺寸、圆形、加载失败占位和头像组
---

头像用于展示用户、应用或站点的图片标识。`VAvatar` 在图片加载失败时会用 `alt` 生成占位文字：单个单词显示首字母，多个单词显示前两个单词的首字母（例如 `Halo Team` 显示 `HT`）。`VAvatarGroup` 用于把多个头像组合在一起。

## 引入

```ts
import { VAvatar, VAvatarGroup } from "@halo-dev/components";
```

## 示例

### 基础用法

```vue preview
<script lang="ts" setup>
import { VAvatar } from "@halo-dev/components";

const avatar = "https://www.halo.run/logo";
</script>

<template>
  <VAvatar :src="avatar" alt="Halo" />
</template>
```

### 不同尺寸

```vue preview
<script lang="ts" setup>
import { VAvatar, VSpace } from "@halo-dev/components";

const avatar = "https://www.halo.run/logo";
</script>

<template>
  <VSpace>
    <VAvatar :src="avatar" alt="Halo" size="xs" />
    <VAvatar :src="avatar" alt="Halo" size="sm" />
    <VAvatar :src="avatar" alt="Halo" size="md" />
    <VAvatar :src="avatar" alt="Halo" size="lg" />
  </VSpace>
</template>
```

### 圆形头像

```vue preview
<script lang="ts" setup>
import { VAvatar } from "@halo-dev/components";

const avatar = "https://www.halo.run/logo";
</script>

<template>
  <VAvatar :src="avatar" alt="Halo" circle />
</template>
```

### 无图片或加载失败

没有图片地址或图片无法加载时，会用 `alt` 生成占位文字：单个单词显示首字母，多个单词显示前两个单词的首字母；没有 `alt` 时显示警告图标。

```vue preview
<script lang="ts" setup>
import { VAvatar, VSpace } from "@halo-dev/components";
</script>

<template>
  <VSpace>
    <VAvatar alt="Halo" />
    <VAvatar alt="Halo Team" />
    <VAvatar />
  </VSpace>
</template>
```

### 自定义尺寸

```vue preview
<script lang="ts" setup>
import { VAvatar } from "@halo-dev/components";

const avatar = "https://www.halo.run/logo";
</script>

<template>
  <VAvatar :src="avatar" alt="Halo" width="64px" height="64px" circle />
</template>
```

### 头像组

`VAvatarGroup` 为组内头像提供默认的尺寸和形状，并让相邻头像产生重叠效果。`VAvatar` 自身显式设置的尺寸、形状、宽度和高度优先于组配置；只有未设置的属性才会继承组上的值。

```vue preview
<script lang="ts" setup>
import { VAvatar, VAvatarGroup } from "@halo-dev/components";

const avatar = "https://www.halo.run/logo";
</script>

<template>
  <VAvatarGroup size="sm" circle>
    <VAvatar :src="avatar" alt="Halo" />
    <VAvatar :src="avatar" alt="Halo" />
    <VAvatar :src="avatar" alt="Halo" />
  </VAvatarGroup>
</template>
```

## VAvatar Props

| 属性     | 类型                                   | 默认值      | 说明                                                       |
| -------- | -------------------------------------- | ----------- | ---------------------------------------------------------- |
| `src`    | `string`                               | `undefined` | 图片地址                                                   |
| `alt`    | `string`                               | `undefined` | 图片替代文本，加载失败时取首字母或前两个单词首字母作为占位 |
| `size`   | `"xs" \| "sm" \| "md" \| "lg" \| "xl"` | `"md"`      | 头像尺寸，`xl` 从 2.28.0 开始支持                          |
| `width`  | `string`                               | `undefined` | 自定义宽度，优先级高于 `size`                              |
| `height` | `string`                               | `undefined` | 自定义高度，优先级高于 `size`                              |
| `circle` | `boolean`                              | `false`     | 是否显示为圆形                                             |

## VAvatarGroup Props

| 属性     | 类型                                   | 默认值      | 说明                                                                                             |
| -------- | -------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------ |
| `size`   | `"xs" \| "sm" \| "md" \| "lg" \| "xl"` | `undefined` | 组内头像的默认尺寸，子头像显式设置 `size` 时以子头像为准；都未设置时使用 `VAvatar` 的默认值 `md` |
| `width`  | `string`                               | `undefined` | 组内头像的默认宽度，子头像显式设置 `width` 时以子头像为准                                        |
| `height` | `string`                               | `undefined` | 组内头像的默认高度，子头像显式设置 `height` 时以子头像为准                                       |
| `circle` | `boolean`                              | `undefined` | 组内头像默认是否显示为圆形，子头像显式设置 `circle` 时以子头像为准；都未设置时为 `false`         |

## Slots

| 组件           | 插槽      | 说明     |
| -------------- | --------- | -------- |
| `VAvatarGroup` | `default` | 头像内容 |
