---
title: 搜索文档语言变体
description: 实现单实例 HaloDocumentVariantProvider 扩展点，为支持语言隔离的搜索引擎提供已发布译文的语言变体
---

搜索文档语言变体扩展点用于让本地化插件在重建或增量刷新搜索索引时，为原始搜索文档补充不同语言的已发布译文。Halo 只在已启用的搜索引擎声明支持语言文档时调用该扩展点。

```java
public interface HaloDocumentVariantProvider extends ExtensionPoint {

    Flux<Variant> variants(HaloDocument source);

    record Variant(String locale, String title, String description, String content, String permalink) {
    }
}
```

- `variants`：返回指定原始文档当前可用的语言变体；不支持该资源或没有译文时返回空流。
- `Variant.locale`：合法的 BCP 47 语言标签，例如 `en`、`zh-Hant`。
- `Variant.title` / `description` / `content` / `permalink`：翻译后的标题、摘要、纯文本正文和该语言版本的公开链接。

实现必须只读取已发布的译文，不能修改传入的原始文档，也不能在索引期间调用翻译服务或产生其他持久副作用。每次最多返回 100 个语言标签不重复的变体；如果提供者返回重复语言、非法标签、`und` 或处理失败，Halo 本次只索引原始文档。

Halo 会为每个变体分配独立的索引 ID，并保留原始文档的资源标识、所有者、分类、标签和可见性。提供者应确保搜索文档设置了 `resourceRef`，以便变体提供者无需从文档类型推断资源类型即可定位原文。

`HaloDocumentVariantProvider` 对应的 `ExtensionPointDefinition` 如下：

```yaml
apiVersion: plugin.halo.run/v1alpha1
kind: ExtensionPointDefinition
metadata:
  name: halo-document-variant-provider
spec:
  className: run.halo.app.search.HaloDocumentVariantProvider
  displayName: "搜索文档语言变体"
  type: SINGLETON
  description: "为支持语言隔离的搜索引擎提供已发布译文变体"
```

即声明 `ExtensionDefinition` 自定义模型对象时对应的 `extensionPointName` 为 `halo-document-variant-provider`。

使用前请参考[搜索引擎](./search-engine.md)的 `supportsLocalizedDocuments()` 契约，以及[搜索文档提供者](./halo-documents-provider.md)的 `resourceRef` 与 `fetchByRef` 说明。完整协作流程请参考[内容本地化（多语言）](../../interaction/content-localization.md)。
