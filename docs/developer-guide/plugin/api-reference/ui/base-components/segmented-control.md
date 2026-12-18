---
title: VSegmentedControl 分段控件
description: 使用 VSegmentedControl 在 Halo 插件中实现互斥的分段切换，支持水平与垂直排列、选项内容对齐、轨道内边距、xs/sm/md/lg/xl 尺寸、整行宽度、图标选项和禁用状态
---

分段控件把少量互斥选项放在同一组中，用于切换视图、筛选条件或模式。与选项卡不同，它始终只有一个选中值，视觉上更像一组按钮。

从 2.28.0 开始，`@halo-dev/components` 提供 `VSegmentedControl`。组件基于 Reka UI 的单选组构建，选中项由滑动指示器标出。同一个版本里，组件支持通过 `itemAlign` 对齐每个选项内部的图标与文字，垂直排列时默认左对齐，并可通过 `trackPadding` 调整胶囊与轨道之间的留白。

Halo 控制台的附件库视图切换、仪表盘设计器断点选择、预览弹窗设备切换，以及用户中心的通知筛选已经使用该组件。

## 引入

```ts
import {
  VSegmentedControl,
  type SegmentedControlOption,
} from "@halo-dev/components";
```

`SegmentedControlOption` 是选项类型，可以在需要显式标注数组类型时使用。

## 示例

### 基础用法

`v-model` 绑定当前选中值，`options` 的每一项至少需要 `value`。通常同时提供 `label`；只显示图标的选项可以省略 `label`，但必须提供 `ariaLabel`。`ariaLabel` 为整个单选组提供无障碍名称，建议始终设置。

```vue preview
<script lang="ts" setup>
import { VSegmentedControl } from "@halo-dev/components";
import { ref } from "vue";

const status = ref("all");

const options = [
  { value: "all", label: "全部" },
  { value: "published", label: "已发布" },
  { value: "draft", label: "草稿" },
];
</script>

<template>
  <div class="space-y-3">
    <VSegmentedControl
      v-model="status"
      aria-label="内容状态"
      :options="options"
    />
    <p class="text-sm text-foreground-muted">当前值：{{ status }}</p>
  </div>
</template>
```

### 带计数的选项

`badge` 在选项文字后显示一个圆角标签，可以是数量或短文本，适合展示文章状态的数量。值为 `undefined`、`null` 或空字符串时不显示。

数字会按当前界面语言格式化，达到 `10000` 时以紧凑形式显示，悬停时提示完整数值。

```vue preview
<script lang="ts" setup>
import { VSegmentedControl } from "@halo-dev/components";
import { ref } from "vue";

const status = ref("");

const options = [
  { value: "", label: "全部", badge: 12 },
  { value: "published", label: "已发布", badge: 8 },
  { value: "draft", label: "草稿", badge: 0 },
  { value: "scheduled", label: "计划发布", badge: "新" },
];
</script>

<template>
  <div class="max-w-full overflow-x-auto">
    <VSegmentedControl
      v-model="status"
      aria-label="内容状态"
      :options="options"
    />
  </div>
</template>
```

计数只用于展示，不会成为选项名称的一部分；选项的无障碍名称仍是 `label`，读屏软件不会逐个播报 `badge` 的内容。

### 尺寸

`size` 提供 `xs`、`sm`、`md`、`lg`、`xl` 五档，默认 `md`；`lg` 和 `xl` 从 2.28.0 开始支持。`xs` 适合筛选栏等紧凑区域，`md` 与 Console 的常规控件高度一致。

```vue preview
<script lang="ts" setup>
import { VSegmentedControl } from "@halo-dev/components";
import { ref } from "vue";

const xs = ref("all");
const sm = ref("all");
const md = ref("all");

const options = [
  { value: "all", label: "全部" },
  { value: "published", label: "已发布" },
  { value: "draft", label: "草稿" },
];
</script>

<template>
  <div class="flex flex-col items-start gap-3">
    <div class="flex items-center gap-3">
      <span class="w-7 text-xs text-foreground-muted">xs</span>
      <VSegmentedControl
        v-model="xs"
        aria-label="内容状态（xs）"
        :options="options"
        size="xs"
      />
    </div>
    <div class="flex items-center gap-3">
      <span class="w-7 text-xs text-foreground-muted">sm</span>
      <VSegmentedControl
        v-model="sm"
        aria-label="内容状态（sm）"
        :options="options"
        size="sm"
      />
    </div>
    <div class="flex items-center gap-3">
      <span class="w-7 text-xs text-foreground-muted">md</span>
      <VSegmentedControl
        v-model="md"
        aria-label="内容状态（md）"
        :options="options"
        size="md"
      />
    </div>
  </div>
</template>
```

### 占满容器宽度

设置 `block` 后控件占满父容器。水平排列时选项等分宽度，垂直排列时选项拉伸到同一宽度。

```vue preview
<script lang="ts" setup>
import { VSegmentedControl } from "@halo-dev/components";
import { ref } from "vue";

const view = ref("list");

const options = [
  { value: "list", label: "列表" },
  { value: "grid", label: "网格" },
];
</script>

<template>
  <div class="w-96 max-w-full">
    <VSegmentedControl
      v-model="view"
      aria-label="视图类型"
      :options="options"
      block
    />
  </div>
</template>
```

### 垂直排列

`orientation` 设为 `vertical` 后选项按列排列。通常同时设置 `block`，让控件具有明确的宽度。

```vue preview
<script lang="ts" setup>
import { VSegmentedControl } from "@halo-dev/components";
import { ref } from "vue";

const section = ref("general");

const options = [
  { value: "general", label: "基本设置" },
  { value: "seo", label: "搜索引擎优化" },
  { value: "advanced", label: "高级设置" },
];
</script>

<template>
  <div class="w-48">
    <VSegmentedControl
      v-model="section"
      aria-label="设置分类"
      :options="options"
      orientation="vertical"
      block
    />
  </div>
</template>
```

### 选项内容对齐

`itemAlign` 控制每个选项内部图标和文字的对齐方式，可选 `start`、`center`、`end`。默认值随排列方向变化：水平排列（`orientation="horizontal"`，默认）居中，垂直排列左对齐，因此垂直分段控件的选项内容会靠左排列，不再出现内容居中、两侧留白不均。需要保持居中时显式传入 `item-align="center"`。

```vue preview
<script lang="ts" setup>
import { VSegmentedControl } from "@halo-dev/components";
import { ref } from "vue";

const start = ref("general");
const end = ref("general");

const options = [
  { value: "general", label: "基本设置" },
  { value: "seo", label: "搜索引擎优化" },
];
</script>

<template>
  <div class="flex flex-wrap items-start gap-6">
    <div class="w-48 space-y-2">
      <span class="text-xs text-foreground-muted">start</span>
      <VSegmentedControl
        v-model="start"
        aria-label="设置分类（start）"
        :options="options"
        orientation="vertical"
        item-align="start"
        block
      />
    </div>
    <div class="w-48 space-y-2">
      <span class="text-xs text-foreground-muted">end</span>
      <VSegmentedControl
        v-model="end"
        aria-label="设置分类（end）"
        :options="options"
        orientation="vertical"
        item-align="end"
        block
      />
    </div>
  </div>
</template>
```

### 轨道内边距

`trackPadding` 以像素为单位设置轨道四周的内边距，即胶囊与轨道之间的留白。默认值随尺寸变化：`xs` 为 2px、`sm` 为 3px、`md`、`lg`、`xl` 为 4px。胶囊高度由轨道高度减去两侧内边距得出，因此调整内边距不会改变控件的外框高度，与 `VButton`、`VTabs` 等控件的高度保持一致。负值按 0 处理。

```vue preview
<script lang="ts" setup>
import { VSegmentedControl } from "@halo-dev/components";
import { ref } from "vue";

const compact = ref("all");
const defaultPadding = ref("all");
const roomy = ref("all");

const options = [
  { value: "all", label: "全部" },
  { value: "published", label: "已发布" },
  { value: "draft", label: "草稿" },
];
</script>

<template>
  <div class="flex flex-col items-start gap-4">
    <div class="flex items-center gap-3">
      <span class="w-20 text-xs text-foreground-muted">2px</span>
      <VSegmentedControl
        v-model="compact"
        aria-label="内容状态（2px 轨道内边距）"
        :options="options"
        :track-padding="2"
      />
    </div>
    <div class="flex items-center gap-3">
      <span class="w-20 text-xs text-foreground-muted">默认</span>
      <VSegmentedControl
        v-model="defaultPadding"
        aria-label="内容状态（默认轨道内边距）"
        :options="options"
      />
    </div>
    <div class="flex items-center gap-3">
      <span class="w-20 text-xs text-foreground-muted">6px</span>
      <VSegmentedControl
        v-model="roomy"
        aria-label="内容状态（6px 轨道内边距）"
        :options="options"
        :track-padding="6"
      />
    </div>
  </div>
</template>
```

### 图标选项

选项可以同时显示图标和文字，也可以只显示图标。仅显示图标时必须提供 `ariaLabel`，它会作为无障碍名称，并同时用作悬停提示。

```vue preview
<script lang="ts" setup>
import {
  IconComputer,
  IconGrid,
  IconList,
  IconPhone,
  IconTablet,
  VSegmentedControl,
} from "@halo-dev/components";
import { markRaw, ref } from "vue";

const view = ref("list");
const device = ref("desktop");

const viewOptions = [
  { value: "list", label: "列表", icon: markRaw(IconList) },
  { value: "grid", label: "网格", icon: markRaw(IconGrid) },
];

const deviceOptions = [
  { value: "desktop", icon: markRaw(IconComputer), ariaLabel: "桌面端" },
  { value: "tablet", icon: markRaw(IconTablet), ariaLabel: "平板" },
  { value: "phone", icon: markRaw(IconPhone), ariaLabel: "手机" },
];
</script>

<template>
  <div class="flex flex-col items-start gap-4">
    <VSegmentedControl
      v-model="view"
      aria-label="视图类型"
      :options="viewOptions"
    />
    <VSegmentedControl
      v-model="device"
      aria-label="预览设备"
      :options="deviceOptions"
    />
  </div>
</template>
```

### 禁用

在控件上设置 `disabled` 会禁用全部选项；在单个选项上设置 `disabled` 只禁用该项。禁用的选项仍然显示，但无法点击或通过键盘选中。

```vue preview
<script lang="ts" setup>
import { VSegmentedControl } from "@halo-dev/components";
import { ref } from "vue";

const status = ref("published");
const locked = ref("published");

const options = [
  { value: "all", label: "全部" },
  { value: "published", label: "已发布" },
  { value: "draft", label: "草稿", disabled: true },
];
</script>

<template>
  <div class="flex flex-col items-start gap-4">
    <VSegmentedControl
      v-model="status"
      aria-label="内容状态"
      :options="options"
    />
    <VSegmentedControl
      v-model="locked"
      aria-label="内容状态（禁用）"
      :options="options"
      disabled
    />
  </div>
</template>
```

### 数值与空字符串

选项值可以是字符串或数字，空字符串和 `0` 也是有效值。下面的例子用数字表示等级。

```vue preview
<script lang="ts" setup>
import { VSegmentedControl } from "@halo-dev/components";
import { ref } from "vue";

const level = ref(0);

const options = [
  { value: 0, label: "关闭" },
  { value: 1, label: "低" },
  { value: 2, label: "高" },
];
</script>

<template>
  <div class="space-y-3">
    <VSegmentedControl
      v-model="level"
      aria-label="通知等级"
      :options="options"
    />
    <p class="text-sm text-foreground-muted">当前值：{{ level }}</p>
  </div>
</template>
```

## Props

| 属性           | 类型                                   | 默认值         | 说明                                                                                           |
| -------------- | -------------------------------------- | -------------- | ---------------------------------------------------------------------------------------------- |
| `modelValue`   | `T`（`string \| number`）              | 无，必填       | 当前选中值，支持 `v-model`                                                                     |
| `options`      | `readonly SegmentedControlOption<T>[]` | 无，必填       | 选项列表，至少需要一项                                                                         |
| `orientation`  | `"horizontal" \| "vertical"`           | `"horizontal"` | 选项排列方向                                                                                   |
| `size`         | `"xs" \| "sm" \| "md" \| "lg" \| "xl"` | `"md"`         | 尺寸，`md` 与 Console 的常规控件高度一致                                                       |
| `block`        | `boolean`                              | `false`        | 是否占满父容器宽度，水平排列时选项等分，垂直排列时选项拉伸                                     |
| `itemAlign`    | `"start" \| "center" \| "end"`         | 见说明         | 选项内容对齐，垂直排列默认 `start`，水平排列默认 `center`                                      |
| `trackPadding` | `number`                               | 见说明         | 轨道内边距（像素），默认 `xs` 2px、`sm` 3px、`md`/`lg`/`xl` 4px，负值按 0 处理，不改变外框高度 |
| `disabled`     | `boolean`                              | `false`        | 是否禁用整个控件                                                                               |
| `ariaLabel`    | `string`                               | `undefined`    | 单选组的无障碍名称，建议始终提供                                                               |

## 选项

`options` 的每一项支持以下字段：

| 字段        | 类型               | 默认值      | 说明                                                            |
| ----------- | ------------------ | ----------- | --------------------------------------------------------------- |
| `value`     | `T`                | 无，必填    | 选项值，支持字符串和数字，空字符串与 `0` 也是有效值             |
| `label`     | `string`           | `undefined` | 可见文字；省略时选项只显示图标，此时必须提供 `ariaLabel`        |
| `icon`      | `Component`        | `undefined` | 图标组件，可以使用 `@halo-dev/components` 导出的图标            |
| `badge`     | `string \| number` | `undefined` | 选项文字后的圆角标签，可用于显示数量或短文本，对辅助技术隐藏    |
| `disabled`  | `boolean`          | `false`     | 是否禁用该选项                                                  |
| `ariaLabel` | `string`           | `undefined` | 选项的无障碍名称，仅在未设置 `label` 时使用，并同时作为悬停提示 |

## Emits

| 事件                | 参数 | 说明                                                |
| ------------------- | ---- | --------------------------------------------------- |
| `update:modelValue` | `T`  | 用户切换选项时触发，支持 `v-model`                  |
| `change`            | `T`  | 用户切换选项时触发，与 `update:modelValue` 同时触发 |

点击当前已选中的选项不会再次触发事件。组件是受控的：如果父组件没有更新 `modelValue`，选中状态不会改变。

## 类型

```ts
type SegmentedControlValue = string | number;
type SegmentedControlOrientation = "horizontal" | "vertical";
type SegmentedControlSize = "xs" | "sm" | "md" | "lg" | "xl";
type SegmentedControlItemAlign = "start" | "center" | "end";

interface SegmentedControlOption<
  T extends SegmentedControlValue = SegmentedControlValue,
> {
  value: T;
  label?: string;
  icon?: Component;
  badge?: string | number;
  disabled?: boolean;
  ariaLabel?: string;
}
```

## 无障碍

组件渲染为 `radiogroup`，每个选项渲染为 `radio`，并通过 `aria-checked` 表示选中状态。请始终提供 `ariaLabel` 或使用可见文字说明这组选项的用途。

键盘操作遵循单选组的交互方式：按 `Tab` 进入选项组，使用方向键在选项之间移动并选中。禁用的选项会被跳过。

仅显示图标的选项必须提供 `ariaLabel`，否则开发环境下会在控制台输出警告。`ariaLabel` 同时作为悬停提示的内容；如果选项有可见的 `label`，则不再使用 `ariaLabel`。

选中项的滑动指示器对辅助技术隐藏。用户在系统中开启「减弱动态效果」后，指示器的滑动动画会自动停用。

如果需要切换的是带面板的内容区域，请使用[选项卡](./tabs.md)；分段控件更适合切换视图、筛选条件或少量模式。
