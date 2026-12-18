---
title: VAlert 提示
description: 使用 VAlert 在 Halo 插件页面中展示成功、信息、警告和错误等提示信息，提供柔和与描边两种外观，支持关闭、自定义图标和操作按钮
---

`VAlert` 用于在页面内展示需要用户注意的信息，提供比 Toast 更持久、比 Dialog 更轻量的提示方式。

从 2.28.0 开始，`VAlert` 使用 `color` 表示语义颜色，接受 `primary`、`neutral`、`danger`、`success`、`warning` 和 `info`，不设置时使用 `neutral`。原有的 `type` 继续有效，计划在 2.31 移除，开发模式下使用会输出警告。

同一版本起，提示默认使用柔和底色外观（`variant="soft"`），即对应语义色的浅色背景，不再显示整圈边框；设置 `variant="outline"` 可改为常规背景加 1px 语义色描边。

从 2.28.0 开始，`VAlert` 会根据颜色自动设置无障碍语义：`danger` 和 `warning` 默认使用 `role="alert"` 与 `aria-live="assertive"`，其他颜色默认使用 `role="status"` 与 `aria-live="polite"`。可以使用 `role` 和 `live` 覆盖默认值，或设置 `role="none"`、`live="off"` 关闭播报。

## 引入

```ts
import { VAlert } from "@halo-dev/components";
```

从 2.28.0 开始还导出了 `AlertRole` 和 `AlertLive` 类型。

`color` 是 2.28.0 起的推荐写法，下面的示例均使用 `color`：

```vue preview
<script lang="ts" setup>
import { VAlert, VSpace } from "@halo-dev/components";
</script>

<template>
  <VSpace direction="column" align="stretch">
    <VAlert color="success" title="已保存" />
    <VAlert color="danger" title="同步失败" />
  </VSpace>
</template>
```

## 示例

### 基础用法

```vue preview
<script lang="ts" setup>
import { VAlert } from "@halo-dev/components";
</script>

<template>
  <VAlert
    color="info"
    title="内容已保存为草稿"
    description="发布前仍可继续编辑，草稿会保留最近一次保存的内容。"
  />
</template>
```

### 不同颜色

```vue preview
<script lang="ts" setup>
import { VAlert, VSpace } from "@halo-dev/components";
</script>

<template>
  <VSpace direction="column" align="stretch">
    <VAlert
      color="success"
      title="站点配置已更新"
      description="新的 SEO 和缓存设置已经生效。"
    />
    <VAlert
      color="info"
      title="发现新版本"
      description="Halo 2.27.0 已发布，包含若干问题修复。"
    />
    <VAlert
      color="warning"
      title="插件需要重新加载"
      description="检测到插件配置发生变化，重新加载后才能应用到前台页面。"
    />
    <VAlert
      color="danger"
      title="同步失败"
      description="远程内容源暂时不可用，请检查网络连接后重试。"
    />
  </VSpace>
</template>
```

### 外观变体

`variant` 控制提示的视觉强度，默认为 `soft`：

```vue preview
<script lang="ts" setup>
import { VAlert, VSpace } from "@halo-dev/components";
</script>

<template>
  <VSpace direction="column" align="stretch">
    <VAlert
      color="info"
      title="默认外观"
      description="使用对应语义色的浅色背景，适合页面内的常规提示。"
    />
    <VAlert
      color="info"
      variant="outline"
      title="描边外观"
      description="常规背景加一圈细描边，适合需要强调边界的内容。"
    />
  </VSpace>
</template>
```

### 带操作按钮

```vue preview
<script lang="ts" setup>
import { VAlert, VButton, VSpace } from "@halo-dev/components";
</script>

<template>
  <VAlert color="warning" title="存在未保存的更改">
    <template #actions>
      <VSpace spacing="sm">
        <VButton size="sm" color="primary">保存</VButton>
        <VButton size="sm">放弃</VButton>
      </VSpace>
    </template>
  </VAlert>
</template>
```

### 不可关闭

```vue preview
<script lang="ts" setup>
import { VAlert } from "@halo-dev/components";
</script>

<template>
  <VAlert
    color="neutral"
    title="只读模式"
    description="当前账号没有修改权限。"
    :closable="false"
  />
</template>
```

### 监听关闭事件

`VAlert` 不会自行隐藏，需要在 `close` 事件中控制显示状态。

```vue preview
<script lang="ts" setup>
import { ref } from "vue";
import { VAlert, VButton, VSpace } from "@halo-dev/components";

const visible = ref(true);
</script>

<template>
  <VSpace direction="column" align="start">
    <VAlert
      v-if="visible"
      title="点击右侧关闭按钮可关闭此提示"
      @close="visible = false"
    />
    <VButton v-if="!visible" @click="visible = true">重新显示</VButton>
  </VSpace>
</template>
```

### 控制读屏播报

`danger` 和 `warning` 提示默认立即播报，其他颜色默认礼貌播报；不需要提示被读屏软件主动播报时，可以关闭 `live`。

```vue preview
<script lang="ts" setup>
import { VAlert, VSpace } from "@halo-dev/components";
</script>

<template>
  <VSpace direction="column" align="stretch">
    <VAlert
      color="danger"
      title="同步失败"
      description="默认作为 alert 立即播报。"
    />
    <VAlert
      color="success"
      title="已保存"
      description="默认作为 status 在空闲时播报。"
    />
    <VAlert
      color="info"
      title="仅视觉提示"
      description="设置 live 为 off 后不主动播报。"
      live="off"
    />
  </VSpace>
</template>
```

## Props

| 属性          | 类型                                                                                             | 默认值          | 说明                                                                                                                            |
| ------------- | ------------------------------------------------------------------------------------------------ | --------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `color`       | `"primary" \| "neutral" \| "danger" \| "success" \| "warning" \| "info" \| "default" \| "error"` | `"neutral"`     | 语义颜色，决定图标和配色，从 Halo 2.28.0 开始支持；兼容值 `default` 和 `error` 分别映射为 `neutral` 和 `danger`，并输出废弃警告 |
| `type`        | `"default" \| "success" \| "info" \| "warning" \| "error"`                                       | `undefined`     | 已废弃，请使用 `color`；同时传入时 `color` 优先，`default` 映射为 `neutral`，`error` 映射为 `danger`，计划在 2.31 移除          |
| `variant`     | `"soft" \| "outline"`                                                                            | `"soft"`        | 外观强度：`soft` 使用语义色的浅色背景，`outline` 使用常规背景加 1px 语义色描边，从 Halo 2.28.0 开始支持                         |
| `title`       | `string`                                                                                         | `""`            | 标题                                                                                                                            |
| `description` | `string`                                                                                         | `""`            | 描述内容                                                                                                                        |
| `closable`    | `boolean`                                                                                        | `true`          | 是否显示关闭按钮                                                                                                                |
| `role`        | `"alert" \| "status" \| "none" \| string`                                                        | 按 `color` 决定 | 无障碍角色：`danger` 和 `warning` 默认 `alert`，其他颜色默认 `status`；`none` 关闭播报语义，从 2.28.0 开始支持                  |
| `live`        | `"assertive" \| "polite" \| "off"`                                                               | 按 `role` 决定  | 读屏播报的紧急程度：`alert` 默认 `assertive`，`none` 默认 `off`，其余默认 `polite`，从 2.28.0 开始支持                          |

## Emits

| 事件    | 参数 | 说明                                 |
| ------- | ---- | ------------------------------------ |
| `close` | -    | 点击关闭按钮时触发，不会自动隐藏提示 |

## Slots

| 插槽          | 说明                                      |
| ------------- | ----------------------------------------- |
| `icon`        | 自定义图标，默认根据 `color` 显示对应图标 |
| `title`       | 自定义标题                                |
| `description` | 自定义描述内容                            |
| `actions`     | 操作区域，显示在描述下方                  |
