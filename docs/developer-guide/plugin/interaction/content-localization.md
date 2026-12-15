---
title: 内容本地化（多语言）
description: 了解 Halo 2.28.0 引入的插件驱动内容本地化能力，包括公开读取作用域、展示边界、自定义数据源、设置与搜索索引协作
---

Halo 2.28.0 起，Core 提供一组插件驱动的内容本地化扩展点：本地化插件负责存储译文、映射字段和解析链接，Core 负责在公开读取时调用本地化插件，并把结果作为展示副本返回。Halo Core 本身不存储译文，也不提供多语言管理界面。

## 读取边界

本地化只影响公开读取的展示结果。数据库和缓存中的源资源、Console API 与内部流程始终保持原文；返回的展示副本不得用于持久化。

- `LocalizationContext` 携带源语言、目标语言、按优先级排列的回退语言和读取作用域，保存在 Reactor 订阅上下文中，通过 `LocalizationContext.current()` 读取。没有上下文时不会推断默认语言，而是保留源值。
- 只有 `PUBLIC_PAGE`、`PUBLIC_API` 和 `SEARCH_INDEX` 作用域会启用投影，并且目标语言与源语言相同时不启用；`CONSOLE` 与 `INTERNAL` 始终禁用投影。
- 插件面向公开页面或公开 API 读取 Extension 时，应注入 `ReactivePresentationExtensionClient`（共享 Bean 名称 `reactivePresentationExtensionClient`），而不是 `ReactiveExtensionClient`。查询与排序作用于源数据，返回的资源则可能已投影为目标语言。管理与内部服务继续使用 `ReactiveExtensionClient`。
- 需要投影非 Extension 对象、设置或链接时，注入 `ResourcePresentationService`（共享 Bean 名称 `resourcePresentationService`）。

`ResourcePresentationService` 提供以下方法：

| 方法                               | 用途                                                     |
| ---------------------------------- | -------------------------------------------------------- |
| `present` / `presentAll`           | 展示单个或一批已授权的 Extension                         |
| `presentObject` / `presentObjects` | 展示非 Extension 的独立对象，由调用方提供 `Ref` 映射函数 |
| `presentSettings`                  | 展示站点、主题或插件设置 `ConfigMap`                     |
| `presentUrl`                       | 展示由当前站点派生的公开链接                             |

Halo 按批调用已启用的 [ResourceLocalizationProvider](../extension-points/server/resource-localization-provider.md)，对单次调用设置超时，并在连续失败或超时后短暂熔断。提供者缺失、超时或返回错误时，公开页面与 API 会自动回退到源内容，不会因此返回错误页。

## 扩展点一览

| 扩展点名称                       | 接口                                                                                         | 类型             | 实现者                    |
| -------------------------------- | -------------------------------------------------------------------------------------------- | ---------------- | ------------------------- |
| `resource-localization-provider` | [ResourceLocalizationProvider](../extension-points/server/resource-localization-provider.md) | `SINGLETON`      | 本地化插件                |
| `localizable-data-source`        | [LocalizableDataSource](../extension-points/server/localizable-data-source.md)               | `MULTI_INSTANCE` | 非 Extension 数据的所有者 |
| `halo-document-variant-provider` | [HaloDocumentVariantProvider](../extension-points/server/halo-document-variant-provider.md)  | `SINGLETON`      | 本地化插件                |

## 公开 API 的 language 参数

公开 API 支持通过可选的 `language` 查询参数请求展示语言，参数值为 BCP 47 语言标签，例如 `zh-CN` 或 `en`。

- 适用于 `/apis/api.*/**` 中除 Console 与用户中心路径之外的公开 `GET`、`HEAD` 请求，以及公开搜索接口 `POST /apis/api.halo.run/v1alpha1/indices/-/search`。
- Halo 会调用已启用的 `ResourceLocalizationProvider.resolveContext(requested, LocalizationScope.PUBLIC_API)` 解析语言；未提供提供者、语言未启用或解析失败时保留源内容。
- 该参数只选择展示语言，不会绕过访问权限校验，也不影响 Console 与用户中心 API。
- OpenAPI 已为匹配的公开操作统一声明可选的 `language` 参数，`@halo-dev/api-client` 中的公开 API 客户端也会包含 `language?: string`。

## 自定义数据源与变更通知

对于存储在 Extension 之外的数据，数据所有者实现 `LocalizableDataSource<T>` 提供只读适配，并在提交变更后发布 `LocalizableResourceChangedEvent`：

1. 数据源通过 `resourceKind()` 返回逻辑 GVK，通过 `recordId`、`fetch`、`list` 提供可公开记录，并按需实现 `permalink`、`revision`、`updatedAt`、`indexable`。
2. 本地化插件读取这些记录并维护译文。数据所有者展示对象时调用 `ResourcePresentationService.presentObjects(sources, refExtractor)`，`refExtractor` 返回的 `Ref` 必须与数据源的 GVK 和 `recordId` 一致。
3. 数据所有者提交新增、更新或删除后，发布 `LocalizableResourceChangedEvent(ref, change)`，其中 `change` 为 `PUBLISHED`、`UPDATED` 或 `DELETED`。订阅方收到事件后应通过数据源重新读取当前记录。Halo 只转发共享事件，不拦截数据库写入。

## 设置、主题与错误页

- 站点设置、主题设置以及插件设置通过 `ReactiveSettingFetcher` / `SettingFetcher` 在公开上下文中读取时会被投影为当前语言，缓存中的源 `ConfigMap` 和设置调谐逻辑不会被修改。Console 读取到的仍是原文。
- 主题模板的 `head` 与 `footer` 处理器、文章模板处理以及错误页处理器会把当前 `LocalizationContext` 传递到响应式调用链；本地化插件解析出的请求上下文可以通过 `LocalizationContext.EXCHANGE_ATTRIBUTE` 写入请求属性，供后续模板与语言解析使用。
- 主题的当前语言优先采用请求属性中的本地化目标语言，其次才是 `language` 查询参数、`language` Cookie、用户语言偏好与 `Accept-Language`。启用本地化后，`site.language` 会返回当前目标语言标签。
- 文章、单页面、分类、标签和作者页面会向模板暴露 `_resourceReference` 变量，值为当前页面所代表资源的 `Ref`；首页、列表页和错误页不设置该变量。本地化插件可据此识别当前页面资源并生成语言切换链接。

## 搜索索引的语言变体

- 本地化插件实现 `HaloDocumentVariantProvider`，返回原始搜索文档的已发布译文变体。Halo 为每个变体分配独立索引 ID，并保留原文的所有者、分类、标签和可见性。
- 搜索引擎实现 `SearchEngine.supportsLocalizedDocuments()` 并返回 `true` 后，Halo 才会请求语言变体，并且在查询时传入 `SearchOption.locale`。引擎需要存储 `HaloDocument.locale` 与 `sourceId`，按请求语言过滤，在 `locale` 为空时只返回原文，并在原文被替换或删除时清理其变体。
- `HaloDocument.locale`、`sourceId` 与 `SearchOption.locale` 是内部字段，不出现在 JSON 与公开 OpenAPI 中；公开搜索通过 `language` 查询参数选择语言。
- 文档提供者应设置 `HaloDocument.resourceRef`，并可实现 `HaloDocumentsProvider.fetchByRef(Ref)` 支持增量刷新。
- 增量刷新和重建分别使用 `HaloDocumentRefreshRequestEvent(source, refs, localizedOnly)` 和 `HaloDocumentRebuildRequestEvent(source, localizedOnly)`。`localizedOnly` 为 `true` 时，如果当前搜索引擎不支持语言文档，Halo 会跳过本次操作。

相关详情可查阅[搜索文档语言变体](../extension-points/server/halo-document-variant-provider.md)、[搜索引擎](../extension-points/server/search-engine.md)、[搜索文档提供者](../extension-points/server/halo-documents-provider.md)和[共享事件](./shared-events.md)。
