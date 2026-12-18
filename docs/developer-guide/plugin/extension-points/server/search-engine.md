---
title: 搜索引擎
description: 实现单实例 SearchEngine 扩展 Halo 搜索文档的增删、清空和查询能力，并按发布状态、类型、作者、分类或标签过滤结果
---

搜索引擎扩展点用于扩展 Halo 的内容搜索能力，例如：使用 Elasticsearch、Meilisearch 等替代内置的 Lucene 搜索引擎。

```java
public interface SearchEngine extends ExtensionPoint {

    boolean available();

    void addOrUpdate(Iterable<HaloDocument> haloDocuments);

    void deleteDocument(Iterable<String> haloDocIds);

    void deleteAll();

    SearchResult search(SearchOption option);

    // 自 Halo 2.28.0 起可用
    default boolean supportsLocalizedDocuments() {
        return false;
    }
}
```

- `available` 方法用于判断搜索引擎是否可用，返回 `true` 表示可用。
- `addOrUpdate` 方法用于添加或更新搜索文档。
- `deleteDocument` 方法用于根据文档 ID 删除搜索文档。
- `deleteAll` 方法用于删除所有搜索文档。
- `search` 方法用于执行搜索，参数 `option` 为搜索选项，返回 `SearchResult` 搜索结果。
- `supportsLocalizedDocuments` 方法自 Halo 2.28.0 起可用，默认返回 `false`。不实现语言文档的已有搜索引擎保持默认值即可；若要启用该能力，必须完整实现语言文档索引契约后才能返回 `true`：存储 `HaloDocument.locale` 与 `sourceId`，按 `SearchOption.locale` 过滤查询，在 `locale` 为空时排除语言变体，并在替换或删除源文档时清理其变体。返回 `true` 后，Halo 会在索引时请求搜索文档的语言变体并向 `search` 传入内容语言。

`SearchOption` 包含以下常用字段：

- `keyword`：搜索关键词。
- `limit`：返回结果数量限制，默认 10，最大 1000。
- `highlightPreTag` / `highlightPostTag`：高亮标签，默认 `<B>` / `</B>`。
- `filterExposed` / `filterRecycled` / `filterPublished`：是否过滤公开/回收站/已发布内容。
- `includeTypes`：包含的文档类型，例如 `post.content.halo.run`、`singlepage.content.halo.run`。
- `includeOwnerNames`：包含的文档所有者。
- `includeCategoryNames` / `includeTagNames`：包含的分类和标签。
- `locale`：内部内容语言字段，自 Halo 2.28.0 起可用；由 Halo 根据当前本地化上下文设置，不从 JSON 反序列化，也不出现在公开 OpenAPI 中。为空时只搜索原始文档。

`HaloDocument` 为搜索文档对象，包含以下字段：

- `id`：全局唯一文档 ID。
- `metadataName`：对应扩展的 metadata name。
- `title`：文档标题。
- `description`：文档描述。
- `content`：文档内容（安全内容，无 HTML 标签）。
- `categories` / `tags`：分类和标签的 metadata name 列表。
- `published` / `recycled` / `exposed`：发布、回收站、公开状态。
- `ownerName`：文档所有者。
- `creationTimestamp` / `updateTimestamp`：创建和更新时间。
- `permalink`：文档永久链接。
- `type`：文档类型，例如 `post.content.halo.run`。
- `locale` / `sourceId`：自 Halo 2.28.0 起可用。`locale` 为语言变体的 BCP 47 内容语言标签，`sourceId` 为派生该变体的原始文档索引 ID；原始文档的这两个字段为空。这两个字段位于 `HaloDocument` 的公开模型中，会出现在 JSON 与公开 OpenAPI 中；`SearchOption.locale` 和 `HaloDocument.resourceRef` 才是内部字段，不参与公开 JSON 与 OpenAPI。
- `resourceRef`：自 Halo 2.28.0 起可用的源资源稳定标识，供语言变体解析与增量刷新使用，不参与 JSON 序列化。

`SearchEngine` 对应的 `ExtensionPointDefinition` 如下：

```yaml
apiVersion: plugin.halo.run/v1alpha1
kind: ExtensionPointDefinition
metadata:
  name: search-engine
spec:
  className: run.halo.app.search.SearchEngine
  displayName: "搜索引擎"
  type: SINGLETON
  description: "扩展内容搜索引擎"
```

即声明 `ExtensionDefinition` 自定义模型对象时对应的 `extensionPointName` 为 `search-engine`。

使用案例可以参考：

- [Halo 内置 Lucene 搜索引擎](https://github.com/halo-dev/halo/blob/58fbb339d49511e221ec760478490e1c880f7d2a/application/src/main/java/run/halo/app/search/lucene/LuceneSearchEngine.java)
- [Meilisearch 搜索插件](https://github.com/halo-sigs/plugin-meilisearch)

资源插件适配本地化搜索和自定义路由的边界见[适配内容本地化](../../interaction/content-localization.md)。
