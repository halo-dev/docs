---
title: 静态资源
description: 在 Halo 主题中通过 Thymeleaf 资源链接和 theme.assets() API 引用 templates/assets 下的样式、脚本与图片
---

通过 [目录结构](./structure.md) 的讲解我们可以知道，目前主题的静态资源统一托管在 `/templates/assets/` 目录下，下面讲解一下如何在模板中使用，大致会分为两种引入方式。

## 模板标签引用

```html
<link rel="stylesheet" th:href="@{/assets/dist/style.css}" />
<script th:src="@{/assets/dist/main.iife.js}"></script>

<img th:src="@{/assets/images/logo.png}" />
```

其中 `@{/assets/dist/style.css}` 表示引用 `/templates/assets/dist/style.css` 文件。最终会被渲染为：

```html
<link rel="stylesheet" href="/themes/my-theme/assets/dist/style.css?v=1.0.0" />
```

当主题的 `spec.version` 非空、资源链接没有已有查询参数，且不是目录路径时，`ThemeLinkBuilder` 会自动追加 `?v={version}`，用于避免主题升级后的浏览器缓存问题，无需在模板中手写版本参数。已有查询参数、目录路径或主题未设置版本时不会追加。

## API 引用

以上方式仅支持在 HTML 标签中使用，且必须使用 `@{}` 包裹才能渲染为正确的路径。如果需要在非 HTML 标签中得到正确的路径，我们提供了 `#theme.assets()` API。

:::info 资源地址无需包含 /assets/
需要注意的是，调用 `#theme.assets()` 的时候，资源地址不需要添加 `/assets/`。
:::

比如我们需要在 JavaScript 中异步获取一些资源：

```html {2}
<script th:inline="javascript">
  loadScript('[(${#theme.assets("/dist/main.iife.js")})]');

  // loadScript('/themes/my-theme/assets/dist/main.iife.js?v=1.0.0');

  function loadScript(url) {
    return new Promise(function (resolve, reject) {
      var script = document.createElement("script");
      script.type = "text/javascript";
      script.src = url;
      script.onload = resolve;
      script.onerror = reject;
      document.head.appendChild(script);
    });
  }
</script>
```

:::info 在 JavaScript 中使用 Thymeleaf
关于在 JavaScript 中使用 Thymeleaf 语法可以参考 Thymeleaf 官方文档：[JavaScript inlining](https://www.thymeleaf.org/doc/tutorials/3.1/usingthymeleaf.html#javascript-inlining)
:::

## #theme.route(path)

与 `#theme.assets()` 类似，`#theme.route()` 用于在非 HTML 标签的场景下得到站点内某个路由的正确地址，路径会基于当前站点的外部访问地址或上下文路径构建：

**引入版本**：2.4.0

```html {2}
<script th:inline="javascript">
  var archivesUrl = '[[${#theme.route("/archives")}]]';

  // archivesUrl 为 '/archives'
</script>
```
