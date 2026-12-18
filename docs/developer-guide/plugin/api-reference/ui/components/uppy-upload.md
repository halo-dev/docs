---
title: UppyUpload
description: 使用 UppyUpload 向指定 API 端点上传文件，配置请求方法、元数据、文件限制和弹窗尺寸，并处理上传成功与错误事件
---

## 使用方式

```vue
<script lang="ts" setup>
import { ref } from "vue";

const policyName = ref("my-test-policy");
const groupName = ref("my-test-group");
</script>

<template>
  <UppyUpload
    endpoint="/apis/api.console.halo.run/v1alpha1/attachments/upload"
    :meta="{
      policyName: policyName,
      groupName: groupName,
    }"
  />
</template>
```

## Props

| 属性名                 | 类型                                                                     | 默认值    | 描述                                                                        |
| ---------------------- | ------------------------------------------------------------------------ | --------- | --------------------------------------------------------------------------- |
| `restrictions`         | `UppyUploadRestrictions`                                                 | undefined | 可选，指定文件类型、大小和数量等限制。                                      |
| `meta`                 | Record\<string, unknown\>                                                | undefined | 可选，要发送的额外元数据。                                                  |
| `autoProceed`          | boolean                                                                  | false     | 可选，在某些操作后自动继续。                                                |
| `allowedMetaFields`    | string[]                                                                 | undefined | 可选，指定允许的元数据字段。                                                |
| `endpoint`             | string                                                                   | 无，必填  | 数据发送到的端点 URL。                                                      |
| `name`                 | string                                                                   | file      | 可选，用于上传的表单字段的名称。                                            |
| `note`                 | string                                                                   | undefined | 可选，任何备注或描述。                                                      |
| `method`               | "GET" \| "POST" \| "PUT" \| "HEAD" \| "get" \| "post" \| "put" \| "head" | post      | 可选，用于请求的 HTTP 方法。                                                |
| `disabled`             | boolean                                                                  | false     | 可选，如果为真，则禁用组件。                                                |
| `width`                | string                                                                   | 750px     | 可选，组件的宽度。                                                          |
| `height`               | string                                                                   | 550px     | 可选，组件的高度。                                                          |
| `doneButtonHandler`    | () => void                                                               | undefined | 可选，完成时调用的处理函数。                                                |
| `allowFileNameEditing` | boolean                                                                  | false     | 可选，是否允许在 Dashboard 中编辑文件名；开启后要求用户填写 `name` 元数据。 |

## Emits

| 事件名称   | 参数                                                                                        | 描述                   |
| ---------- | ------------------------------------------------------------------------------------------- | ---------------------- |
| `uploaded` | `response`: `UppyUploadSuccessResponse` 类型，表示上传成功的响应。                          | 当文件上传成功时触发。 |
| `error`    | `file`: 出错的文件；`response`: `{ status, body }` 形式的错误响应，无响应时为 `undefined`。 | 当文件上传出错时触发。 |
