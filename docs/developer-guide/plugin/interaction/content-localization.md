---
title: 适配内容本地化
description: 说明业务插件如何适配 Halo 内容本地化，包括字段声明、公开读取、自定义路由、SEO 与搜索
---

自 Halo 2.28.0 起，Core 提供语言上下文、公开读取边界、展示投影入口与稳定资源标识。业务插件通过 YAML 清单声明可翻译字段，提供可公开读取的数据与稳定资源身份，并通过展示边界返回当前语言内容。本地化插件实现 `ResourceLocalizationProvider`，负责读取字段声明、存储译文、实现投影以及处理管理界面和前台语言路由。

## 职责边界

| 能力       | 职责                                                                                                    |
| ---------- | ------------------------------------------------------------------------------------------------------- |
| 字段与数据 | Core 提供 `LocalizableDataSource`；业务插件提供 YAML 字段清单或实现数据源；本地化插件读取声明并存储译文 |
| 展示投影   | Core 提供读取边界；本地化插件实现投影；业务插件通过边界读取公开数据                                     |
| 路由与 SEO | Core 提供上下文、链接映射与资源标识；语言入口和标签由相关插件或主题处理                                 |
| 搜索       | Core 定义文档与变体契约；业务插件提供稳定 `resourceRef` 与按需增量刷新                                  |

## 字段与数据

可翻译字段必须显式声明，不能根据字段名、URL 或值内容推断。业务插件通过 YAML 清单描述资源 GVK、字段位置、类型、格式和策略。译文或本地化展示副本不得写回源数据。Extension 的公开可见性与索引资格由清单中的 `visibility` 约束；非 Extension 数据还由 `LocalizableDataSource` 负责公开资格与 `indexable()`。

### Extension 类型

**1. 定义资源**

按[自定义模型](../api-reference/server/extension.md)定义并注册 Extension，并在 `src/main/resources/extensions` 中提供资源 YAML：

```yaml title="src/main/resources/extensions/notices.yaml"
apiVersion: example.com/v1alpha1
kind: Notice
metadata:
  name: welcome
spec:
  title: Welcome
  contentHtml: <p>Welcome</p>
status:
  permalink: /notices/welcome
```

**2. 声明可翻译字段**

资源 YAML 只描述业务数据，不能表示哪些字段可翻译。字段清单需放在带清单标签的 `ConfigMap` 中，并在 `data` 的 YAML 中使用相同 `apiVersion`、`kind`：

```yaml title="src/main/resources/extensions/notice-localization.yaml"
apiVersion: v1alpha1
kind: ConfigMap
metadata:
  name: example-notice-localization
  labels:
    multilingual.halo.run/resource-manifest: "true"
    plugin.halo.run/plugin-name: notice-plugin
data:
  notice.yaml: |
    apiVersion: example.com/v1alpha1
    kind: Notice
    titleField: title
    permalinkPointer: /status/permalink
    fields:
      - key: title
        pointer: /spec/title
        type: TEXT
        label: 标题
        required: true
      - key: body
        pointer: /spec/contentHtml
        type: TEXT
        format: HTML
        label: 正文
    documents:
      - htmlField: body
```

`multilingual.halo.run/resource-manifest: "true"` 标记字段清单；`plugin.halo.run/plugin-name` 填写所属插件的 `metadata.name`。同一 GVK 只声明一份生效清单，清单由本地化插件读取，Core 不解析字段映射。

清单主体参数如下：

| 参数                                  | 说明                                                                                                              |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `apiVersion`、`kind`                  | 目标资源 GVK；Extension 必须与注册模型一致，非 Extension 必须与 `resourceKind()` 一致。                           |
| `titleField`、`summaryField`          | 引用 `fields[].key`，用于资源标题与摘要。                                                                         |
| `permalinkPointer`、`linkPointers`    | 原文公开地址的 JSON Pointer，以及需要按当前语言改写的公开链接；仅 Extension 使用，非 Extension 由数据源方法提供。 |
| `revisionPointer`、`updatedAtPointer` | Extension 中用于判断译文新鲜度、更新时间的字段指针。                                                              |
| `fields`                              | 可翻译字段白名单，见下表。                                                                                        |
| `documents`                           | HTML 与可编辑源码的绑定，见下表。                                                                                 |
| `fieldCollections`                    | 动态键值字段集合，通过 `namespace`、`pointer`、`valueField`、`entries` 等声明。                                   |
| `visibility`                          | 翻译、公开与索引资格规则，见下表。                                                                                |

`fields[]` 中每个字段的声明如下：

| 参数                                    | 说明                                                                   |
| --------------------------------------- | ---------------------------------------------------------------------- |
| `key`                                   | 稳定且唯一的语义键，不能从展示文本生成；升级时应保持兼容。             |
| `pointer`                               | 指向源对象字段的绝对非根 JSON Pointer，与其他字段不能重叠。            |
| `type`                                  | 可选 `TEXT`、`IMAGE`、`LINK`、`NUMBER`、`BOOLEAN`、`OBJECT`、`ARRAY`。 |
| `format`                                | 仅 `TEXT` 使用，可选 `PLAIN_TEXT`、`HTML`、`RAW_CONTENT`。             |
| `policy`                                | 可选 `TRANSLATE`、`REPLACE`、`PRESERVE`。                              |
| `label`、`required`、`multiline`        | 展示名称及必填、多行编辑设置。                                         |
| `properties`、`items`                   | `OBJECT` 的子属性、`ARRAY` 的元素类型。                                |
| `identityField`、`independentStructure` | 数组元素身份，以及是否允许增删或重排。                                 |

`TEXT` 默认 `TRANSLATE`，`IMAGE`、`LINK` 默认 `REPLACE`，`NUMBER`、`BOOLEAN` 默认 `PRESERVE`；`RAW_CONTENT` 应显式设置 `policy: REPLACE`。对象和数组的默认策略为 `REPLACE`，具体字段由其子字段策略决定。

`documents[]` 用于成对声明 HTML 与可编辑源码：

| 参数        | 说明                                                                      |
| ----------- | ------------------------------------------------------------------------- |
| `htmlField` | 必填，引用 `format: HTML` 的字段键。                                      |
| `rawField`  | 可选，引用另一个 `format: RAW_CONTENT` 的字段键。                         |
| `rawType`   | 源码格式，默认 `HTML`；声明 `rawField` 时可设为 `markdown` 等受支持格式。 |

`visibility` 控制 Extension 的可见性与索引资格：

| 参数                                              | 说明                                                                                                                                       |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `eligible`                                        | 是否进入翻译目录和投影；规则支持 `equals`、`notEquals`、`notBlank`。                                                                       |
| `publiclyVisible`、`publishedLabel`、`publicRule` | 公开可见性；Extension 默认不公开，需至少声明其中一项。`publishedLabel` 指向值为 `true` 的标签，`publicRule` 使用与 `eligible` 相同的规则。 |
| `indexableRule`                                   | 在公开可见基础上限制搜索索引、Sitemap 和语言关联。                                                                                         |

Core 只在公开读取时把已加载的源对象交给 `ResourceLocalizationProvider`，不会自动识别字段。投影结果必须保持输入顺序与数量，不修改源对象，也不在公开读取阶段执行翻译任务。

### 非 Extension 类型

自定义数据表或独立模型中的公开数据应实现 `LocalizableDataSource<T>`，声明 `extensionPointName: localizable-data-source` 的 `ExtensionDefinition`，并提供与 `resourceKind()` 对应 GVK 一致的字段清单。清单使用相同格式，但 `pointer` 指向 DTO 序列化后的 JSON。

```java
@Component
public class NoticeDataSource implements LocalizableDataSource<NoticeDto> {
    public static final GroupVersionKind GVK =
            new GroupVersionKind("example.com", "v1alpha1", "Notice");

    @Override
    public GroupVersionKind resourceKind() {
        return GVK;
    }

    @Override
    public String recordId(NoticeDto record) {
        return record.id();
    }

    @Override
    public Mono<NoticeDto> fetch(String id) {
        return noticeService.findPublic(id);
    }

    @Override
    public Mono<ListResult<NoticeDto>> list(PageRequest page) {
        return noticeService.listPublic(page);
    }
}
```

- `fetch`、`list` 自行完成授权和公开资格校验，只返回非阻塞、脱离持久层的 DTO。
- `recordId` 必须稳定；`resourceKind`、`recordId` 与展示、事件中的 `Ref` 必须一致。
- `permalink` 返回原文公开地址；`indexable` 控制是否进入搜索索引、Sitemap 和语言关联；`updatedAt`、`revision` 按需提供。

公开读取时，先加载并授权 DTO，再通过展示服务映射为当前语言：

```java
return presentation.presentObjects(
        notices,
        notice -> Ref.of(notice.id(), NoticeDataSource.GVK));
```

数据提交变更后发布 `LocalizableResourceChangedEvent`（`PUBLISHED`、`UPDATED` 或 `DELETED`）。事件只携带 `Ref` 与变更类型，不携带内容，也不代替业务持久化。完整接口见[非 Extension 本地化数据源](../extension-points/server/localizable-data-source.md)。

## 公开读取与自定义路由

### 使用公开读取边界

查询、过滤和排序作用于源数据，展示投影只影响最终结果，且不授予访问权限。公开 Finder 与公开 API 仍须完成原有权限和公开资格校验。

| 场景                    | 使用方式                                                                     |
| ----------------------- | ---------------------------------------------------------------------------- |
| 读取 Extension          | 注入只读的 `ReactivePresentationExtensionClient`                             |
| 已加载的 Extension 列表 | 调用 `ResourcePresentationService.present` 或 `presentAll`                   |
| 非 Extension DTO        | 调用 `presentObject` 或 `presentObjects`，并提供稳定的 `Ref` 映射            |
| 插件设置                | 调用 `presentSettings`；通过 `ReactiveSettingFetcher` 读取时由 Core 自动处理 |
| 当前语言的公开链接      | 调用 `presentUrl`，不要自行拼接语言前缀                                      |

`ReactivePresentationExtensionClient` 只读；写入、Console 和内部流程继续使用 `ReactiveExtensionClient`。公开页面应使用 `ReactiveSettingFetcher`；阻塞式 `SettingFetcher` 不会继承当前 `LocalizationContext`，也不适用于 WebFlux 链路。

### 处理语言上下文 {#localization-context}

- 公开 API：Core 为 `/apis/api.*/**` 下未被排除规则命中的 `GET`、`HEAD` 及公开搜索接口解析 `language`（BCP 47）；未传、未启用或解析失败时返回源内容，且不从 `Accept-Language` 推断。
- 前台页面：语言入口由本地化插件定义。业务插件按源路径注册路由，不要重复解析或写死语言前缀。
- 自定义入口：自行构造 `LocalizationContext`，同时写入请求属性和 Reactor 订阅上下文。
- `PUBLIC_PAGE` 用于页面，`PUBLIC_API` 用于公开 API；`SEARCH_INDEX` 仅供搜索文档构建使用，不能用于公开读取边界；`CONSOLE` 与 `INTERNAL` 不会启用投影。

`LocalizationContext` 不是线程本地变量，不要在脱离请求链的异步任务或新订阅中读取。响应式链路使用 `LocalizationContext.current()`，跨 `ServerWebExchange` 或 Thymeleaf 边界时使用 `LocalizationContext.EXCHANGE_ATTRIBUTE`：

```java
exchange.getAttributes().put(LocalizationContext.EXCHANGE_ATTRIBUTE, context);
return chain.filter(exchange)
        .contextWrite(view -> view.put(LocalizationContext.class, context));
```

### 提供当前资源标识 {#resource-reference}

Core 会为文章、单页面、分类、标签和作者页提供 `_resourceReference`。自定义页面若代表单个可本地化资源，也应设置 `ModelConst.RESOURCE_REFERENCE`，值为 `run.halo.app.extension.Ref`：

```java
var model = new HashMap<String, Object>();
model.put(ModelConst.TEMPLATE_ID, "plugin:notice-plugin:notice");
model.put(ModelConst.RESOURCE_REFERENCE, Ref.of(notice));
model.put("notice", localizedNotice);
```

- Extension 使用 `Ref.of(extension)`；非 Extension 数据使用 `Ref.of(recordId, GVK)`。名称必须稳定，不能取自标题、slug 或译文。
- `_resourceReference` 不会自动翻译模型变量，只供本地化或 SEO 插件识别当前资源。
- 首页、普通列表页和错误页不设置；分类、标签或作者归档页代表对应资源，应设置该资源的 `Ref`。

模板名称与 `_templateId` 约定见[在插件中提供主题模板](../api-reference/server/template-for-theme.md)。

## SEO 与公开地址

Core 不会自动为自定义页面生成多语言 `canonical`、`hreflang`、`og:url`、`og:locale` 或 Sitemap；它只提供语言上下文、展示投影入口、`_resourceReference` 和 `presentUrl`。语言关联标签与地址策略由项目启用的本地化或 SEO 插件决定，资源地址、可见性和索引资格按前文的数据契约提供。

业务插件需注意：

- 页面标题、描述、分享文案和 JSON-LD 使用展示边界返回的本地化数据，不假设插件会翻译任意拼接文本。
- 模板包含标准 `<head>`，优先复用[主题模板布局](../api-reference/server/template-for-theme.md)；已有插件输出语言关联标签时不要重复生成，否则由主题或业务插件统一处理。

## 搜索索引 {#search-index}

- 资源插件实现 `HaloDocumentsProvider`，在 `HaloDocument` 中设置稳定的 `resourceRef`；需要增量刷新时实现 `fetchByRef(Ref)`，资源变化时按需发布添加、刷新或删除事件。
- 本地化插件通过 `HaloDocumentVariantProvider` 提供已发布译文变体；Core 仅在搜索引擎支持语言文档时请求变体。
- 搜索引擎如需按语言隔离检索，须完整实现 `SearchEngine.supportsLocalizedDocuments()`：保存 `locale` 与 `sourceId`，按 `SearchOption.locale` 过滤并在其为空时排除变体，替换或删除源文档时清理旧变体。

相关契约见[搜索文档提供者](../extension-points/server/halo-documents-provider.md)和[搜索引擎](../extension-points/server/search-engine.md)。
