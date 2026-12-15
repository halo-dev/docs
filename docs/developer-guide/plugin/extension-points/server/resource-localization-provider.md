---
title: 资源本地化提供者
description: 实现单实例 ResourceLocalizationProvider 扩展点，为公开页面、公开 API 与搜索索引解析语言上下文并投影资源、对象、设置和链接
---

资源本地化提供者扩展点用于让插件为 Halo 的公开读取提供多语言展示，例如：由外部多语言插件提供已发布译文，在不修改源数据的前提下返回当前语言的展示副本。

```java
public interface ResourceLocalizationProvider extends ExtensionPoint {

    default Mono<LocalizationContext> resolveContext(Locale requested, LocalizationScope scope) {
        return Mono.empty();
    }

    default <T extends Extension> Mono<List<T>> localizeExtensions(List<T> sources, LocalizationContext context) {
        return Mono.just(sources);
    }

    default <T> Mono<List<T>> localizeObjects(
            List<T> sources, Function<T, Ref> refExtractor, LocalizationContext context) {
        return Mono.just(sources);
    }

    default Mono<ConfigMap> localizeSettings(ConfigMap source, LocalizationContext context) {
        return Mono.just(source);
    }

    default String localizeUrl(String url, LocalizationContext context) {
        return url;
    }
}
```

- `resolveContext`：将公开 API 显式请求的语言标签解析为已配置的本地化上下文；返回空表示保留源内容。
- `localizeExtensions`：将已加载的 Extension 列表投影为展示副本，返回结果必须保持原顺序和数量，并且不能修改传入的源实例。
- `localizeObjects`：投影非 Extension 的展示对象，调用方通过 `refExtractor` 提供稳定的 `Ref` 标识。
- `localizeSettings`：投影站点、主题或插件设置 `ConfigMap` 中的展示值，不能原地修改源 `ConfigMap`。
- `localizeUrl`：将本站公开链接改写为目标语言，保留查询参数和锚点；外部、后台和不支持的链接保持不变，返回 `null` 表示保留原链接。

实现必须保持非阻塞和只读：不得在公开读取期间写入译文、触发机器翻译或修改源数据；没有展示值变化时返回原实例。Halo 会在公开作用域内按批调用提供者，并设置单次调用超时、熔断和失败回退，提供者缺失、超时或报错时公开页面与 API 会回退到源内容。

`ResourceLocalizationProvider` 对应的 `ExtensionPointDefinition` 如下：

```yaml
apiVersion: plugin.halo.run/v1alpha1
kind: ExtensionPointDefinition
metadata:
  name: resource-localization-provider
spec:
  className: run.halo.app.localization.ResourceLocalizationProvider
  displayName: "资源本地化提供者"
  type: SINGLETON
  description: "为公开读取提供语言上下文、资源与对象投影、设置与链接本地化"
```

即声明 `ExtensionDefinition` 自定义模型对象时对应的 `extensionPointName` 为 `resource-localization-provider`。

需要投影自定义模型之外的数据时，可配合[非 Extension 本地化数据源](./localizable-data-source.md)；需要为搜索索引提供译文时，可配合[搜索文档语言变体](./halo-document-variant-provider.md)。完整协作流程请参考[内容本地化（多语言）](../../interaction/content-localization.md)。
