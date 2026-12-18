---
title: v-tooltip
description: 使用 v-tooltip 指令为 Halo 插件界面中的任意元素添加简短提示文字，在用户悬停或聚焦图标、按钮等控件时说明其用途
---

此指令用于在任何元素上添加一个提示框，在 Console 中已全局注册；脱离 Console 使用时，可以从 `@halo-dev/components` 引入 `vTooltip` 并注册。完整选项见基础组件的 [Tooltip 文字提示](../base-components/tooltip.md)。

## 使用方式

```vue preview
<script lang="ts" setup>
import { IconDeleteBin, vTooltip } from "@halo-dev/components";
</script>

<template>
  <IconDeleteBin
    v-tooltip="'删除此文档'"
    class="text-foreground-muted text-xl"
  />
</template>
```
