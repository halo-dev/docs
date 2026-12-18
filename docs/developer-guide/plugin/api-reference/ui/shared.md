---
title: 共享工具库
description: 使用 Halo 2.22.0 起提供的 @halo-dev/ui-shared 共享工具库，获取用户、站点和 UI Provider 状态，并调用日期、权限及附件等通用工具
---

从 Halo 2.22 开始，Halo 为插件的 UI 部分提供了共享的工具库并放置在了 `@halo-dev/ui-shared` 中，利用这些工具，可以减少部分开发工作量。

使用这些工具需要将插件项目的 `@halo-dev/ui-shared`（前 [@halo-dev/console-shared](../../api-changelog.mdx#halo-devconsole-shared-改名)）依赖升级到 2.22.0。并在发布新版本插件时，将 [plugin.yaml#spec.requires](../../basics/manifest.md#字段详解) 提升到 `>=2.22.0`。

## stores

用于共享常用的全局状态，使用此工具，需要先安装 Pinia 依赖：

```bash
pnpm install pinia
```

### uiPlugins

从 Halo 2.26.0 开始，可以通过 `stores.uiPlugins()` 查询当前页面发现的插件和已激活主题的 UI provider 状态。使用此 API 时，需要将 `@halo-dev/ui-shared` 和 `@halo-dev/ui-plugin-bundler-kit` 升级到 2.26.0 或更高版本，并将插件的 `spec.requires` 设置为不低于 Halo 2.26.0。

```ts
import { stores } from "@halo-dev/ui-shared";
import { computed } from "vue";

const uiPlugins = stores.uiPlugins();

// 是否在当前 provider 列表中
uiPlugins.isEnabled("plugin-search");

// 当前页面中是否已经成功注册
const searchRegistered = computed(() =>
  uiPlugins.isRegistered("plugin-search"),
);

// 读取 Halo 提供的只读状态
uiPlugins.get("plugin-search");
```

主题 provider 使用 `theme:{metadata.name}` 作为名称，例如 `theme:theme-earth`。

#### 属性

- `registrations`：只读的 provider 注册记录列表。

每条记录包含：

```ts
interface UiPluginRegistration {
  name: string;
  type: "plugin" | "theme";
  version: string;
  status: "pending" | "registered" | "failed";
}
```

#### 方法

- `get(name)`：返回指定 provider 的只读注册记录，不存在时返回 `undefined`。
- `isEnabled(name)`：是否在当前页面的 provider 描述中被发现，不代表其 UI 已经注册成功。
- `isRegistered(name)`：当前页面中是否已经成功完成 UI 注册。

该 store 由 Halo 管理，插件不应尝试修改注册记录，也不应依赖 provider 的加载或注册顺序。需要检测其他插件是否启用时，应使用 `isEnabled` 代替 `window.PluginName` 或 `window.enabledUiPlugins`；不支持通过该 store 获取、调用或导入其他 provider 的 `PluginModule`。

### currentUser

用于获取当前登录用户的信息，示例：

```vue title="ui/src/MyComponent.vue"
<script lang="ts" setup>
import { stores } from "@halo-dev/ui-shared";
import { storeToRefs } from "pinia";

const userStore = stores.currentUser();

// 获取当前用户信息，在插件中通常无需手动调用，此方法会在 /console 和 /uc 初始化页面时调用一次，用户更新自己资料后也会同步更新。
await userStore.fetchCurrentUser();

// 访问用户数据
console.log(userStore.currentUser?.user.metadata.name);

// 检查是否为匿名用户
console.log(userStore.isAnonymous);

// 或使用 storeToRefs 保持响应性
const { currentUser, isAnonymous } = storeToRefs(stores.currentUser());
</script>
```

#### 属性

- `currentUser`: 当前登录用户的详细信息，类型为 `DetailedUser | undefined`
- `isAnonymous`: 是否为匿名用户，类型为 `boolean`

#### 方法

- `fetchCurrentUser()`: 从服务器获取当前用户信息，返回 `Promise<void>`

### globalInfo

用于获取当前网站的全局配置信息，示例：

```vue title="ui/src/MyComponent.vue"
<script lang="ts" setup>
import { stores } from "@halo-dev/ui-shared";
import { storeToRefs } from "pinia";

const globalInfoStore = stores.globalInfo();

// 获取全局信息，在插件中通常无需手动调用，此方法会在 /console 和 /uc 初始化页面时调用一次
await globalInfoStore.fetchGlobalInfo();

// 访问全局配置
console.log(globalInfoStore.globalInfo?.externalUrl);
console.log(globalInfoStore.globalInfo?.siteTitle);

// 或使用 storeToRefs 保持响应性
const { globalInfo } = storeToRefs(stores.globalInfo());
</script>
```

#### 属性

- `globalInfo`: 全局配置信息，类型为 `GlobalInfo | undefined`，当前接口返回以下字段：
  - `externalUrl`: 外部访问地址
  - `siteTitle`: 站点标题
  - `timeZone`: 时区
  - `locale`: 语言区域
  - `allowAnonymousComments`: 是否允许匿名评论
  - `allowRegistration`: 是否允许注册
  - `favicon`: 网站图标
  - `postSlugGenerationStrategy`: 文章 Slug 生成策略
  - `mustVerifyEmailOnRegistration`: 注册时是否必须验证邮箱

#### 方法

- `fetchGlobalInfo()`: 从服务器获取全局配置信息，返回 `Promise<void>`

## utils

提供了一些常用的工具方法，包括时间日期格式化、权限判断、附件处理、ID 生成等。

### date

日期时间处理工具，基于 [dayjs](https://day.js.org/) 实现。

`format()`、`timeAgo()` 等方法的语言取决于 dayjs 当前 locale。默认使用英文；在 Console 中会随界面语言调用 `setLocale`，独立使用时需自行设置。

#### format(date, format?)

格式化日期为字符串。

**参数：**

- `date`: 要格式化的日期（string | Date | undefined | null）
- `format`: 格式化字符串，默认为 `"YYYY-MM-DD HH:mm"`

**返回值：** 格式化后的日期字符串，如果日期为空则返回空字符串

**示例：**

```ts
import { utils } from "@halo-dev/ui-shared";

utils.date.format(new Date()); // "2025-11-05 14:30"
utils.date.format("2025-10-22", "YYYY/MM/DD"); // "2025/10/22"
utils.date.format(null); // ""
```

#### toISOString(date)

将日期转换为 ISO 8601 格式字符串。

**参数：**

- `date`: 要转换的日期（string | Date | undefined | null）

**返回值：** ISO 8601 格式的日期字符串，如果日期为空则返回空字符串

**示例：**

```ts
import { utils } from "@halo-dev/ui-shared";

utils.date.toISOString(new Date("2025-10-22")); // "2025-10-22T00:00:00.000Z"
```

#### toDatetimeLocal(date)

将日期转换为 HTML5 datetime-local 输入框格式。

**参数：**

- `date`: 要转换的日期（string | Date | undefined | null）

**返回值：** datetime-local 格式的字符串（YYYY-MM-DDTHH:mm），如果日期为空则返回空字符串

**示例：**

```ts
import { utils } from "@halo-dev/ui-shared";

utils.date.toDatetimeLocal(new Date("2025-10-22 14:30")); // "2025-10-22T14:30"
```

#### timeAgo(date)

获取从当前时间到指定日期的相对时间描述。

**参数：**

- `date`: 目标日期（string | Date | undefined | null）

**返回值：** 人类可读的相对时间字符串（如 `"2 小时后"`、`"3 天前"`），如果日期为空则返回 `undefined`

**示例：**

```ts
import { utils } from "@halo-dev/ui-shared";

utils.date.setLocale("zh-CN");

// 假设当前时间是 2025-10-22
utils.date.timeAgo("2025-10-23"); // "1 天后"
utils.date.timeAgo("2025-10-21"); // "1 天前"
utils.date.timeAgo("2025-11-22"); // "1 个月后"
```

#### setLocale(locale)

设置日期格式化与相对时间使用的语言。支持 `en`、`es`、`zh`、`en-US`、`es-ES`、`zh-CN`、`zh-TW`，不支持的语言会回退到英文。

**示例：**

```ts
import { utils } from "@halo-dev/ui-shared";

utils.date.setLocale("zh-CN");
utils.date.timeAgo("2025-10-21"); // "1 天前"
utils.date.setLocale("en");
utils.date.timeAgo("2025-10-21"); // "a day ago"
```

#### dayjs

原始的 dayjs 实例，如果上述方法不能满足需求，可以手动调用 dayjs 方法，具体使用文档可查阅：[Day.js](https://day.js.org/zh-CN/)。

### permission

权限判断工具，用于检查当前用户是否具有指定的权限。

#### has(permissions, any?)

检查用户是否具有指定的权限。

**参数：**

- `permissions`: 要检查的权限数组（Array\<string\>）
- `any`: 是否满足任意一个权限即可，默认为 `true`
  - `true`: 只要有任意一个权限匹配即返回 true
  - `false`: 必须所有权限都匹配才返回 true

**返回值：** boolean

**特殊情况：**

- 在插件中，Console 会在初始化时设置当前用户的权限；在独立环境或测试中需先调用 `utils.permission.setUserPermissions(permissions)`，否则调用 `has()` 会抛出 `Error("User permissions not set in PermissionUtils")`
- 如果用户拥有通配符权限 `*`，则始终返回 true
- 如果不需要检查任何权限（空数组），则返回 true
- 如果用户没有任何权限，则返回 false

**示例：**

```ts
import { utils } from "@halo-dev/ui-shared";

// 假设当前用户拥有 ["system:posts:manage", "system:attachments:view"]

// 检查是否拥有任意一个权限
utils.permission.has(["system:posts:manage"], true); // true
utils.permission.has(["system:comments:manage"], true); // false

// 检查是否拥有所有权限
utils.permission.has(["system:posts:manage", "system:attachments:view"], false); // true

utils.permission.has(
  ["system:posts:manage", "system:attachments:manage"],
  false,
); // false
```

#### getUserPermissions()

获取当前设置的用户权限列表。

**返回值：** Array\<string\> | undefined

**示例：**

```ts
import { utils } from "@halo-dev/ui-shared";

const permissions = utils.permission.getUserPermissions();
console.log(permissions); // ["system:posts:manage", "system:attachments:view"]
```

### attachment

附件处理工具，提供附件 URL 获取、缩略图获取、数据格式转换等功能。

#### getThumbnailUrl(url, size)

为指定的图片 URL 生成缩略图 URL。

**参数：**

- `url`: 原始图片 URL（string）
- `size`: 缩略图尺寸（"XL" | "L" | "M" | "S"）
  - `"XL"`: 1600px
  - `"L"`: 1200px
  - `"M"`: 800px
  - `"S"`: 400px

**返回值：** 缩略图 URL（string）

**处理逻辑：**

1. 如果 `size` 不是有效取值，原样返回原始 URL
2. 如果 URL 是 `data:` URL，原样返回
3. 如果 URL 与当前站点同源或以 `/` 开头：添加 `?width={尺寸}` 查询参数
4. 如果 URL 是外部链接：通过 Halo 的缩略图 API 代理

**示例：**

```ts
import { utils } from "@halo-dev/ui-shared";

// 本地图片
utils.attachment.getThumbnailUrl("/uploads/image.jpg", "M");
// 返回: "/uploads/image.jpg?width=800"

// 当前域名图片
utils.attachment.getThumbnailUrl("https://example.com/image.jpg", "S");
// 返回: "https://example.com/image.jpg?width=400" (如果当前域名是 example.com)

// 外部图片
utils.attachment.getThumbnailUrl("https://external.com/image.jpg", "L");
// 返回: "/apis/api.storage.halo.run/v1alpha1/thumbnails/-/via-uri?uri=https%3A%2F%2Fexternal.com%2Fimage.jpg&width=1200"
```

#### handleThumbnailError(event, originalUrl)

当缩略图请求失败时，将图片元素回退到原始 URL。缩略图接口只会代理已登记为附件的外部链接，未登记的外部链接会请求失败，因此建议在 `<img>` 的 `error` 事件中使用。

**示例：**

```vue
<script lang="ts" setup>
import { utils } from "@halo-dev/ui-shared";

const url = "https://external.com/image.jpg";
</script>

<template>
  <img
    :src="utils.attachment.getThumbnailUrl(url, 'S')"
    @error="utils.attachment.handleThumbnailError($event, url)"
  />
</template>
```

#### getUrl(attachment)

从附件对象中提取 URL。

**参数：**

- `attachment`: 附件对象（string | Attachment | AttachmentSimple）

**返回值：** URL 字符串（string | undefined）。如果传入的值不是字符串、Attachment 或 AttachmentSimple，则抛出 `Error("Invalid attachment")`。

**示例：**

```ts
import { utils } from "@halo-dev/ui-shared";

// 字符串 URL
utils.attachment.getUrl("https://example.com/image.jpg");
// 返回: "https://example.com/image.jpg"

// Attachment 对象
utils.attachment.getUrl(attachmentObject);
// 返回: attachmentObject.status?.permalink

// AttachmentSimple 对象
utils.attachment.getUrl({ url: "https://example.com/image.jpg" });
// 返回: "https://example.com/image.jpg"
```

#### convertToSimple(attachment)

将附件对象转换为简化格式。

**参数：**

- `attachment`: 附件对象（string | Attachment | AttachmentSimple）

**返回值：** AttachmentSimple | undefined。如果传入的值不是字符串、Attachment 或 AttachmentSimple，则抛出 `Error("Invalid attachment")`。

**AttachmentSimple 类型：**

```ts
interface AttachmentSimple {
  url: string;
  alt?: string;
  mediaType?: string;
}
```

**示例：**

```ts
import { utils } from "@halo-dev/ui-shared";

// 字符串 URL
utils.attachment.convertToSimple("https://example.com/image.jpg");
// 返回: { url: "https://example.com/image.jpg" }

// Attachment 对象
utils.attachment.convertToSimple(attachmentObject);
// 返回: {
//   url: attachmentObject.status?.permalink || "",
//   alt: attachmentObject.spec.displayName,
//   mediaType: attachmentObject.spec.mediaType
// }

// AttachmentSimple 对象
utils.attachment.convertToSimple({
  url: "https://example.com/image.jpg",
  alt: "Image",
});
// 返回: { url: "https://example.com/image.jpg", alt: "Image" }
```

### id

ID 生成工具，用于生成唯一且可排序的标识符。基于 [uuid](https://github.com/uuidjs/uuid) 包实现。

#### uuid()

生成一个 RFC 4122 版本 7 的 UUID 字符串。

**返回值：** UUID v7 字符串（string）

**特点：**

- UUID v7 保持创建顺序与时间顺序大致一致
- 适合用于需要按时间排序的场景（如数据库记录、日志条目等）
- 符合 RFC 4122 标准

**示例：**

```ts
import { utils } from "@halo-dev/ui-shared";

const id = utils.id.uuid();
console.log(id); // "018f1c2e-4fcb-7d04-9f21-1a2b3c4d5e6f"

// 可以用于生成唯一的资源标识
const resourceId = utils.id.uuid();
```

## events

全局的事件总线，目前仅提供插件配置更新的事件，用于在插件中及时知晓用户修改了插件配置，然后重新获取插件配置数据。

### 使用示例

```vue title="ui/src/MyComponent.vue"
<script lang="ts" setup>
import { events } from "@halo-dev/ui-shared";

// 监听事件
events.on("core:plugin:configMap:updated", (data) => {
  console.log(`插件 ${data.pluginName} 的配置已更新`);
  console.log(`配置组：${data.group}`);
});
</script>
```

### 可用事件

- `core:plugin:configMap:updated`: 当插件的配置映射更新时触发
  - `pluginName`: 插件名称（string）
  - `group`: 配置组名称（string）
