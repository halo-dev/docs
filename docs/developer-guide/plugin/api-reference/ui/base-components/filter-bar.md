---
title: VFilterBar 筛选栏
description: 使用 VFilterBar 在 Halo 插件中组合列表筛选控件，空间不足时自动收纳为统一筛选面板，并提供一键清除和自定义筛选入口
---

筛选栏把列表页的多个筛选控件放在同一行，并统一管理清除操作。宽屏时每个筛选各自展开面板，空间不足时自动收纳为一个统一的筛选面板，触发按钮上显示已启用的筛选数量。

**引入版本**：2.28.0

## 引入

```ts
import {
  VFilterBar,
  VFilterBarItem,
  useFilterBarEntry,
} from "@halo-dev/components";
```

`VFilterBar` 是容器，`VFilterDropdown` 和 `VFilterDateRangeDropdown` 放进容器后会注册为筛选栏的一项。`VFilterBarItem` 和 `useFilterBarEntry` 用于把自定义控件接入筛选栏。

## 示例

### 组合筛选下拉

```vue preview
<script lang="ts" setup>
import { VFilterBar, VFilterDropdown } from "@halo-dev/components";
import { ref } from "vue";

const status = ref<string>();
const author = ref<string>();

const statusOptions = [
  { label: "已发布", value: "published" },
  { label: "草稿", value: "draft" },
  { label: "定时发布", value: "scheduled" },
];

const authorOptions = [
  { label: "张三", value: "zhangsan" },
  { label: "李四", value: "lisi" },
];
</script>

<template>
  <VFilterBar>
    <VFilterDropdown v-model="status" label="状态" :options="statusOptions" />
    <VFilterDropdown
      v-model="author"
      label="作者"
      searchable
      :options="authorOptions"
    />
  </VFilterBar>
</template>
```

筛选栏里的筛选下拉使用紧凑样式：未选择时只显示标签，选择后标签后面以胶囊样式显示当前值，不再显示「状态：已发布」这样的整段文字；`VFilterDropdown` 的 `variant` 在筛选栏内会被忽略。

### 自动收纳

默认的 `toolbar` 模式在视口宽度小于 1024px（Tailwind `lg` 断点）时隐藏行内筛选，改为显示一个筛选图标按钮。按钮上的角标是已启用的筛选数量，点击后展开统一面板：面板先列出全部筛选项，当前的筛选值显示在对应项右侧，点击某一项后进入该筛选的选项面板，可以选择选项、点击「清除」，或点击「返回」回到筛选项列表。选择选项后会自动返回筛选项列表并更新右侧的当前值。

```vue preview
<script lang="ts" setup>
import {
  VFilterBar,
  VFilterDateRangeDropdown,
  VFilterDropdown,
} from "@halo-dev/components";
import { ref } from "vue";

const status = ref<string>();
const createdAt = ref<{ start?: string; end?: string }>();
</script>

<template>
  <VFilterBar>
    <VFilterDropdown
      v-model="status"
      label="状态"
      :options="[
        { label: '已发布', value: 'published' },
        { label: '草稿', value: 'draft' },
      ]"
    />
    <VFilterDateRangeDropdown v-model="createdAt" label="创建时间" />
  </VFilterBar>
</template>
```

收纳由视口宽度而不是父容器宽度决定：容器变窄不会触发收纳，只有视口宽度不足 1024px 时才会显示筛选图标按钮。设置 `collapsible` 为 `false` 可以始终保留行内筛选；把 `mode` 设为 `inline` 时筛选始终可见，空间不足时换行显示，不会收纳。

如果没有任何可以出现在统一面板中的筛选项（例如只设置了外部筛选，或者自定义控件没有注册为筛选项），窄屏下不会显示统一筛选图标按钮，避免展开一个空面板；清除按钮仍按筛选状态正常显示。已禁用的筛选项会在统一面板中显示为禁用，无法选择或展开；正在查看的筛选项变为禁用时，面板会返回筛选项列表。

### 一键清除

任意筛选有值时，筛选栏最前面出现一个清除按钮，点击后清空所有已注册的筛选，并触发 `clear` 事件。如果页面中还有不属于筛选栏的筛选条件，可以用 `hasExternalFilters` 让它们也计入筛选状态，并在 `clear` 事件里重置：

```vue preview
<script lang="ts" setup>
import { VFilterBar, VFilterDropdown } from "@halo-dev/components";
import { ref } from "vue";

const keyword = ref("");
const status = ref<string>();
</script>

<template>
  <div class="space-y-3">
    <input
      v-model="keyword"
      placeholder="搜索标题"
      class="rounded-base border border-input border-solid px-2 py-1 text-sm"
    />
    <VFilterBar :has-external-filters="!!keyword" @clear="keyword = ''">
      <VFilterDropdown
        v-model="status"
        label="状态"
        :options="[
          { label: '已发布', value: 'published' },
          { label: '草稿', value: 'draft' },
        ]"
      />
    </VFilterBar>
  </div>
</template>
```

`hasExternalFilters` 适合只有一个外部筛选条件的场景，此时它在统一触发按钮上也计为 1 个已启用筛选。如果有多个外部筛选条件需要分别计数，改用 `externalFilterCount` 传入实际数量，它会和筛选栏内可出现在统一面板中的筛选项一起计入 `activeCount`、触发按钮的角标和无障碍名称；未设置 `externalFilterCount` 时才按 `hasExternalFilters` 计算。

通过 `clear` 插槽可以替换默认的清除按钮，插槽参数为 `clear`、`hasFilters` 和 `clearDisabled`。

禁用或只读的筛选不会被共享清除操作清空。只有在筛选栏内存在生效的筛选、没有生效的外部筛选、且栏内没有任何可清除的筛选项时，清除按钮才会被禁用；存在外部筛选时清除按钮保持可用，以便通过 `clear` 事件重置外部条件。替换默认按钮时可以用 `clearDisabled` 同步禁用状态，`VFilterBar` 实例也暴露了同名属性。

### 接入自定义筛选

自定义控件可以直接放进筛选栏，但需要先通过 `VFilterBarItem` 或 `useFilterBarEntry` 注册，才能参与共享清除；只有还提供了面板内容（`VFilterBarItem` 的 `panel` 插槽，或条目的 `getOptions` / `renderPanel`）时，它才会出现在窄屏的统一面板中并计入 `activeCount`。`VFilterBarItem` 的默认插槽渲染自定义触发器，`panel` 插槽渲染该筛选在统一面板中的内容：

```vue preview
<script lang="ts" setup>
import { VFilterBar, VFilterBarItem } from "@halo-dev/components";
import { computed, ref } from "vue";

const priority = ref<string>();

const options = [
  { label: "高", value: "high" },
  { label: "普通", value: "normal" },
  { label: "低", value: "low" },
];

const summary = computed(
  () => options.find((option) => option.value === priority.value)?.label,
);

function select(value: string, close: () => void) {
  priority.value = value;
  close();
}
</script>

<template>
  <VFilterBar>
    <VFilterBarItem
      label="优先级"
      :active="!!priority"
      :summary="summary"
      @clear="priority = undefined"
    >
      <select
        v-model="priority"
        class="rounded-base border border-input border-solid px-2 py-1 text-sm"
      >
        <option :value="undefined">全部</option>
        <option
          v-for="option in options"
          :key="option.value"
          :value="option.value"
        >
          {{ option.label }}
        </option>
      </select>
      <template #panel="{ close }">
        <div class="p-1.5">
          <button
            v-for="option in options"
            :key="option.value"
            type="button"
            class="hover:bg-surface-muted flex w-full items-center rounded-sm px-2.5 py-2 text-left text-sm"
            @click="select(option.value, close)"
          >
            {{ option.label }}
          </button>
        </div>
      </template>
    </VFilterBarItem>
  </VFilterBar>
</template>
```

触发器需要自己处理展开和收起，统一面板只负责在窄屏时提供入口。`active` 决定该项是否计入已启用数量，`summary` 是统一面板中显示在右侧的当前值。

直接使用 `useFilterBarEntry` 注册时，还可以提供 `isDisabled` 和 `getCanClear` 回调：`isDisabled` 返回 `true` 时该项在统一面板中显示为禁用、无法展开；`getCanClear` 返回 `false` 时清除该项的操作会被跳过，只有这类筛选有值时共享清除按钮也会禁用。省略时视为未禁用且可清除。

## VFilterBar Props

| 属性                  | 类型                           | 默认值      | 说明                                                                                                       |
| --------------------- | ------------------------------ | ----------- | ---------------------------------------------------------------------------------------------------------- |
| `label`               | `string`                       | `undefined` | 统一筛选面板的标题，未设置时使用组件库内置文案                                                             |
| `panelWidth`          | `string`                       | `"22rem"`   | 统一筛选面板的宽度                                                                                         |
| `mode`                | `"toolbar" \| "inline"`        | `"toolbar"` | `toolbar` 在窄屏收纳，`inline` 始终显示并允许换行                                                          |
| `collapsible`         | `boolean`                      | `true`      | 是否允许收纳，仅在 `toolbar` 模式下生效                                                                    |
| `spacing`             | `"xs" \| "sm" \| "md" \| "lg"` | `"sm"`      | 筛选控件之间的间距                                                                                         |
| `clearLabel`          | `string`                       | `undefined` | 清除按钮的无障碍标签，未设置时使用组件库内置文案                                                           |
| `hasExternalFilters`  | `boolean`                      | `false`     | 筛选栏之外是否有生效的筛选条件，用于共享同一个清除按钮；未设置 `externalFilterCount` 时计为 1 个已启用筛选 |
| `externalFilterCount` | `number`                       | `undefined` | 筛选栏之外生效的筛选条件数量，会与栏内筛选一起计入 `activeCount`、统一触发按钮的角标和无障碍名称           |

## VFilterBar 事件

| 事件    | 参数 | 说明                                       |
| ------- | ---- | ------------------------------------------ |
| `clear` | -    | 点击清除后触发，筛选栏内的筛选也已同时清空 |

## VFilterBar 插槽

| 插槽      | 参数                                   | 说明           |
| --------- | -------------------------------------- | -------------- |
| `default` | -                                      | 筛选控件       |
| `clear`   | `clear`、`hasFilters`、`clearDisabled` | 自定义清除按钮 |

## VFilterBar 暴露的属性与方法

通过模板引用访问：

| 属性/方法       | 说明                                                                                                                          |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `hasFilters`    | 是否有生效的筛选条件                                                                                                          |
| `activeCount`   | 已启用的筛选项数量，只统计可出现在统一面板中的栏内筛选，以及通过 `externalFilterCount` 或 `hasExternalFilters` 计入的外部筛选 |
| `clearDisabled` | 当前是否没有可清除的筛选，清除按钮据此禁用                                                                                    |
| `clearAll()`    | 清空筛选栏内所有可清除的筛选                                                                                                  |

## VFilterBarItem Props

| 属性         | 类型      | 默认值      | 说明                                             |
| ------------ | --------- | ----------- | ------------------------------------------------ |
| `label`      | `string`  | 无，必填    | 统一面板中显示的筛选名称                         |
| `active`     | `boolean` | `false`     | 当前筛选是否有值                                 |
| `summary`    | `string`  | `undefined` | 统一面板中显示在名称右侧的当前值                 |
| `panelWidth` | `string`  | `undefined` | 该项在统一面板中的宽度，未设置时使用筛选栏的宽度 |

## VFilterBarItem 事件与插槽

| 事件/插槽 | 参数    | 说明                                                  |
| --------- | ------- | ----------------------------------------------------- |
| `clear`   | -       | 筛选栏请求清除该项时触发                              |
| `default` | -       | 自定义筛选触发器                                      |
| `panel`   | `close` | 该项在统一面板中的内容，调用 `close()` 返回筛选项列表 |

## useFilterBarEntry

`VFilterBarItem` 适合简单的自定义筛选。需要完全控制注册逻辑时，可以在自己的组件里调用 `useFilterBarEntry(entry)`，把标签、状态、清除方法和面板渲染函数注册到最近的筛选栏：

```ts
import { useFilterBarEntry } from "@halo-dev/components";
import { h } from "vue";

useFilterBarEntry({
  getLabel: () => "优先级",
  isActive: () => !!priority.value,
  getSummary: () => summary.value,
  clear: () => {
    priority.value = undefined;
  },
  // PriorityOptions 是自定义的面板组件
  renderPanel: ({ close }) =>
    h(PriorityOptions, {
      onSelect: (value: string) => {
        priority.value = value;
        close();
      },
    }),
});
```

回调在筛选栏渲染时调用，应读取响应式状态，不要只在注册时计算一次值。没有 `getOptions` 也没有 `renderPanel` 的项不会出现在统一面板中，也不计入 `activeCount` 和窄屏角标；但只要 `isActive` 返回 `true`，它仍会计入 `hasFilters` 并参与共享清除。

## 类型

| 类型               | 定义                                                         |
| ------------------ | ------------------------------------------------------------ |
| `FilterBarMode`    | `"toolbar" \| "inline"`                                      |
| `FilterBarSpacing` | `"xs" \| "sm" \| "md" \| "lg"`                               |
| `FilterBarEntry`   | 自定义筛选项的注册对象，字段均为回调，完整定义见组件类型声明 |
