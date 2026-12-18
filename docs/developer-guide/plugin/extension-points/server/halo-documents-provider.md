---
title: 搜索文档提供者
description: 实现 HaloDocumentsProvider 扩展点，为 Halo 搜索引擎返回文章、页面等可索引文档及类型标识，并注册对应的多实例扩展定义
---

搜索文档提供者扩展点用于为 Halo 搜索引擎提供可索引的文档数据，例如：文章、页面等。当重建搜索索引时，Halo 会收集所有启用的文档提供者，获取它们提供的文档数据并写入搜索引擎。

```java
public interface HaloDocumentsProvider extends ExtensionPoint {

    Flux<HaloDocument> fetchAll();

    String getType();

    // 自 Halo 2.28.0 起可用
    default Mono<HaloDocument> fetchByRef(Ref ref) {
        return Mono.empty();
    }
}
```

- `fetchAll` 方法用于获取所有文档数据，返回 `Flux<HaloDocument>`。`HaloDocument` 包含标题、内容、分类、标签等字段。
- `getType` 方法返回文档类型标识，例如 `post.content.halo.run`、`singlepage.content.halo.run`。
- `fetchByRef` 方法自 Halo 2.28.0 起可用，用于按稳定的 `Ref` 获取单个源文档以进行增量索引刷新；不拥有该资源或找不到可索引文档时返回空，默认实现始终返回空。

自 Halo 2.28.0 起，提供者应在返回的 `HaloDocument` 中设置 `resourceRef`，以便搜索文档语言变体和增量刷新处理器识别源资源，而无需从 `type` 推断资源类型。`HaloDocumentsProvider#fetchByRef` 返回空不会导致已有索引条目被删除；需要从索引移除资源时，应发布 `HaloDocumentDeleteRequestEvent`。

`HaloDocumentsProvider` 对应的 `ExtensionPointDefinition` 如下：

```yaml
apiVersion: plugin.halo.run/v1alpha1
kind: ExtensionPointDefinition
metadata:
  name: halo-documents-provider
spec:
  className: run.halo.app.search.HaloDocumentsProvider
  displayName: "搜索文档提供者"
  type: MULTI_INSTANCE
  description: "提供用于重建搜索索引的文档数据"
```

即声明 `ExtensionDefinition` 自定义模型对象时对应的 `extensionPointName` 为 `halo-documents-provider`。

使用案例可以参考：

- [文章搜索文档提供者](https://github.com/halo-dev/halo/blob/58fbb339d49511e221ec760478490e1c880f7d2a/application/src/main/java/run/halo/app/search/post/PostHaloDocumentsProvider.java)
- [Meilisearch 搜索插件](https://github.com/halo-sigs/plugin-meilisearch)

自定义资源适配本地化搜索的接入要点见[适配内容本地化](../../interaction/content-localization.md#search-index)。
