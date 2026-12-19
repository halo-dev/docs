---
title: 非 Extension 本地化数据源
description: 实现多实例 LocalizableDataSource 扩展点，让非 Extension 存储的公开数据以只读适配方式接入 Halo 内容本地化
---

非 Extension 本地化数据源扩展点用于让数据所有者插件把存储在 Extension 之外的数据（例如自定义数据表）以只读方式暴露给本地化插件，由本地化插件读取并生成、存储译文，而不需要 Halo Core 了解字段映射。

```java
public interface LocalizableDataSource<T> extends ExtensionPoint {

    GroupVersionKind resourceKind();

    String recordId(T record);

    Mono<T> fetch(String id);

    Mono<ListResult<T>> list(PageRequest page);

    default String permalink(T record) {
        return "";
    }

    default String revision(T record) {
        return "";
    }

    default @Nullable Instant updatedAt(T record) {
        return null;
    }

    default boolean indexable(T record) {
        return true;
    }
}
```

- `resourceKind`：该资源类型的逻辑 `GroupVersionKind`，必须与通过 `ResourcePresentationService.presentObjects` 展示对象时 `refExtractor` 返回的 `Ref` 以及发布事件时使用的 `Ref` 一致。
- `recordId`：稳定的记录标识，不能取自译文标题或翻译后的链接。
- `fetch` / `list`：按标识读取或分页列出可公开访问的记录，返回脱离持久层的 DTO。
- `permalink` / `revision` / `updatedAt` / `indexable`：可选的原文公开链接、译文新鲜度校验版本、最后更新时间，以及是否允许出现在搜索索引、站点地图和 `hreflang` 中。

实现必须自行完成读取授权和公开资格校验（排除草稿、私有记录与运营数据），保持非阻塞，且不得返回受管持久化实体。

数据所有者在提交变更后发布 `LocalizableResourceChangedEvent`，通知事件消费者该公开记录已变化。消费者在采取动作前应按需通过数据源重新读取当前记录。该事件是 `@SharedEvent`，只携带稳定的 `Ref` 与变更类型（`PUBLISHED`、`UPDATED`、`DELETED`），不携带内容，也不会拦截数据库写入。

`LocalizableDataSource` 对应的 `ExtensionPointDefinition` 如下：

```yaml
apiVersion: plugin.halo.run/v1alpha1
kind: ExtensionPointDefinition
metadata:
  name: localizable-data-source
spec:
  className: run.halo.app.localization.LocalizableDataSource
  displayName: "非 Extension 本地化数据源"
  type: MULTI_INSTANCE
  description: "由数据所有者为非 Extension 实体提供只读公开数据访问适配"
```

即声明 `ExtensionDefinition` 自定义模型对象时对应的 `extensionPointName` 为 `localizable-data-source`。

展示自定义模型之外的数据时，数据所有者通过 `ResourcePresentationService.presentObjects(sources, refExtractor)` 获取当前语言下的展示副本，并提供与 `resourceKind()` 对应 GVK 一致的 YAML 字段清单。字段清单格式、公开路由和 SEO 接入边界见[适配内容本地化](../../interaction/content-localization.md)。
