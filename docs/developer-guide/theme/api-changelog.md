---
title: API 变更日志
description: 按 Halo 版本记录主题开发 API 的新增与变更，涵盖 UI 扩展、页面布局契约、Finder API、FormKit 表单组件和模板表达式，便于判断兼容范围并完成适配
---

## 2.28.1

### 站点设置 > 新增深色主题 Logo 与 `site.darkLogo`

自 Halo 2.28.1 起，站点基本设置支持分别配置浅色主题 Logo 和深色主题 Logo，主题可通过 `site.darkLogo` 读取深色主题 Logo；未配置或仅包含空白字符时，`site.darkLogo` 会自动回退为 `site.logo`。详细文档可查阅：[站点设置](../../guide/use/settings.md#基本设置)和[全局变量](./global-variables.mdx#site)。

## 2.28.0

### 内容样式 > 新增 `@halo-dev/content-css` 包

从 Halo 2.28.0 开始，可以在编辑器之外使用 `@halo-dev/content-css` 渲染富文本，统一使用 `.halo-content` 类名和 `--halo-content-*` 设计变量。详细文档可查阅：[内容样式](./content-styles.md)。

### 模板变量新增 `_resourceReference`

自 Halo 2.28.0 起，文章、单页面、分类、标签和作者页面向模板暴露 `_resourceReference` 变量，值为当前页面所代表资源的稳定 `Ref` 标识；首页、列表页与错误页不提供该变量。详细说明可查阅[文章模板变量](./template-variables/post.mdx)、[单页面模板变量](./template-variables/page.mdx)、[分类归档](./template-variables/category.mdx)、[标签归档](./template-variables/tag.mdx)和[作者归档](./template-variables/author.mdx)。

### 主题展示支持本地化上下文

自 Halo 2.28.0 起，启用内容本地化插件后，主题请求会携带 `LocalizationContext` 解析出的目标语言：当前语言优先采用该上下文，其次按 `language` 查询参数、Cookie、用户偏好和 `Accept-Language` 解析；`site` 中的站点、SEO 与主题设置返回当前语言的展示值，`site.language` 反映目标语言标签。未启用本地化插件时行为与之前一致。插件页面与自定义路由的适配方式见[适配内容本地化](../plugin/interaction/content-localization.md)。

### 文章 Finder API > 默认排序仅对置顶文章应用置顶优先级

从 Halo 2.28.0 开始，文章 Finder API 的默认排序仅对置顶文章应用 `spec.priority`；取消置顶的文章即使保留了历史优先级，也会按发表时间倒序、`metadata.name` 升序参与排序。详细文档可查阅：[文章 Finder API#list](./finder-apis/post.mdx#list)。

### 独立页面 Finder API > 默认排序改用置顶优先级索引字段

从 Halo 2.28.0 开始，独立页面列表的默认排序由 `spec.pinned desc, spec.priority asc` 调整为 `spec.pinned desc, spec.pinnedPriority desc`。`spec.pinnedPriority` 是索引派生字段：置顶时取 `spec.priority`，未置顶时为 `0`，与文章 Finder API 的置顶排序保持一致。详细文档可查阅：[独立页面 Finder API#list](./finder-apis/single-page.mdx#listpagesize)。

### 文章 Finder API > 新增 `cursor(postName, params)` 方法

在 2.28.0 中，文章 Finder API 新增了 `cursor(postName, params)` 方法，用于按与 `list({...})` 相同的分类、标签、作者、置顶状态和排序条件获取相邻文章。分页参数 `page` 和 `size` 会被忽略，当前文章不在查询结果中时返回空的导航结果。详细文档可查阅：[文章 Finder API#cursor(postName, params)](./finder-apis/post.mdx#cursorpostname-params)。

### 表单定义 > `array` 组件支持折叠面板模式

从 Halo 2.28.0 开始，表单定义中的 `array` 组件新增 `itemFormMode` 参数，默认值 `modal` 保持原有行为，设为 `accordion` 时条目改为在当前表单中以内联折叠面板展开编辑，适合在主题设置等表单中就地修改对象数组。详细文档可查阅：[表单定义#array](../../developer-guide/form-schema.md#array)。

### 作者归档 > 不再要求文章贡献者角色

从 Halo 2.28.0 开始，作者归档页移除了对文章贡献者角色的要求。只要作者有至少一条当前访问者可见的已发布文章即可访问，否则返回 404；用户不存在时 `author` 回退到 `ghost` 用户，`_resourceReference` 仍使用 URL 中的 `name`。详细文档可查阅：[作者归档](./template-variables/author.mdx)。

### 主题 UI 扩展 > 适配 2.28 样式分层与设计变量

从 Halo 2.28.0 开始，Console 和用户中心固定声明 CSS 层序，主题 UI provider 的样式也会插入在该声明之后。主题 UI 扩展应将样式输出到 `halo-plugins` 及其子层，接入 `@halo-dev/design-tokens`，并检查旧色板、`secondary` 语义色移除及内置组件 API 变更。旧 IIFE 产物在 Halo 2.28 上可能出现 `require is not defined`，建议使用 `@halo-dev/ui-plugin-bundler-kit@2.28.0` 输出 ESM 并进行实机验证。详细说明可查阅：[UI 扩展](./ui-plugin.md)、[样式与设计变量](../plugin/basics/ui/styles.md)和[插件 API 变更日志](../plugin/api-changelog.mdx)。

## 2.27.0

### 导航菜单 Finder API > 新增 `getByNames(names)` 方法

在 2.27.0 中，导航菜单 Finder API 新增了 `getByNames(names)` 方法，用于批量获取多个菜单及其菜单项树。结果保持传入顺序，重复标识只保留第一次出现的位置，不存在的菜单会被跳过。详细文档可查阅：[导航菜单 Finder API#getByNames](./finder-apis/menu.mdx#getbynamesnames)。

## 2.26.0

### 文章分类 > 层级关系改用 `spec.parent`

从 Halo 2.26.0 开始，文章分类通过子分类的 `spec.parent` 记录层级关系。`spec.children` 已弃用，仅为旧数据兼容而保留，不会随分类层级调整继续更新。主题需要获取分类树或直接子分类时，应使用 [`categoryFinder.listAsTree(name)`](./finder-apis/category.mdx#listastreename)。

### 导航菜单 > 层级关系改用 `spec.parent`

从 Halo 2.26.0 开始，菜单项通过 `MenuItem.spec.menuName` 归属菜单，并通过 `MenuItem.spec.parent` 记录层级关系。`Menu.spec.menuItems` 和 `MenuItem.spec.children` 已弃用，仅为旧数据兼容而保留。主题应使用 `menuFinder` 返回的 `MenuVo.menuItems` 和 `MenuItemVo.children` 渲染菜单树。详细文档可查阅：[导航菜单 Finder API](./finder-apis/menu.mdx)。

### 主题支持提供 ESM UI 扩展

主题可以继续复用插件的 `PluginModule` 契约扩展 Console 和 UC。从 Halo 2.26.0 开始，主题 UI provider 支持 ESM、异步 JavaScript 和 CSS 分块，并与插件使用相同的共享运行时依赖和失败隔离机制；已有 IIFE 主题 UI 产物继续兼容。详细文档请参考 [UI 扩展](./ui-plugin.md)。

### 主题目录结构 > 新增页面布局契约

在 2.26.0 中，主题可以通过 `templates/layout.html` 提供 `html(head, content)` 片段，让插件前台页面复用当前主题的页面外壳。Halo 会在主题安装、更新或重载后检查这个模板，并通过 `Theme.status.pageLayout` 暴露 `SUPPORTED`、`MISSING` 或 `INVALID` 状态；未适配或校验异常时，使用布局契约的插件页面会回退到 Halo 内置布局。详细文档可查阅：[页面布局契约](./page-layout.md)。

### 文章 Finder API > `list({...})` 支持按置顶状态筛选

在 2.26.0 中，文章 Finder API 的 `list({...})` 方法新增了可选的 `pinned` 参数。设置为 `true` 时仅返回置顶文章，设置为 `false` 时仅返回非置顶文章；不传时保持原有查询行为。详细文档可查阅：[文章 Finder API#list](./finder-apis/post.mdx#list)。

## 2.25.0

### 表单定义 > `select` 选项支持图标和描述

在 2.25.0 中，`select` 表单类型的选项对象新增了 `icon` 与 `description` 字段，可在下拉选项中展示图标和辅助说明；使用远程动态数据源时，也可以通过 `requestOption.iconField` 与 `requestOption.descriptionField` 映射响应字段。详细文档可查阅：[表单定义#select](../../developer-guide/form-schema.md#select)。

### 主题目录结构 > 新增根目录预览图

在 2.25.0 中，主题可以在根目录提供 `screenshot.png`、`screenshot.jpeg`、`screenshot.jpg` 或 `screenshot.webp` 作为 Console 主题预览图。Halo 会按此顺序识别第一个可读文件，并将访问地址写入 `Theme.status.screenshot`。详细文档可查阅：[目录结构](./structure.md)。

### 模板表达式对象 > 新增 `#halo.matchVersion(constraint)` 方法

在 2.25.0 中，我们为主题模板新增了 `#halo.matchVersion(constraint)` 方法，用于判断当前运行的 Halo 版本是否满足指定的语义化版本范围。主题开发者可以用它为依赖新版 Halo 能力的模板片段添加条件渲染，从而避免仅为局部功能提高整个主题的 `spec.requires` 版本要求。详细文档可查阅：[全局变量#halo.matchVersion](./global-variables.mdx#halomatchversionconstraint)。

### 文章 Finder API > 新增 `cursorByCategory(postName)` 方法

我们为文章 Finder API 新增了 `cursorByCategory(postName)` 方法，用于获取当前文章主分类下的上一篇 / 下一篇文章。主分类为文章 `spec.categories` 中的第一个分类，且只匹配同一分类，不会包含子分类中的文章。

同时，Public API `GET /apis/api.content.halo.run/v1alpha1/posts/{name}/navigation` 新增了可选的 `scope=category` 查询参数，用于获取同一主分类下的文章导航。详细文档可查阅：[文章 Finder API#cursorByCategory](./finder-apis/post.mdx#cursorbycategorypostname)。

## 2.24.1

### 文章 Finder API > 新增 `random(maxSize)` 方法

在 2.24.1 中，我们为文章 Finder API 新增了 `random(maxSize)` 方法，用于随机获取文章列表。详细文档可查阅：[文章 Finder API#random](./finder-apis/post.mdx#randommaxsize)。

## 2.23.0

### 表单定义 > Iconify 表单类型新增 `sizing` 参数

在 2.23.0 中，Iconify 表单类型默认不再显示图标大小选项，如果需要让用户设置图标大小，可以配置 `sizing` 参数，详细文档可查阅：[表单定义#Iconify](../../developer-guide/form-schema.md#iconify)

## 2.22.8

### 表单定义 > 新增 `toggle` 表单类型

在 2.22.8 中，我们为 FormKit 表单新增了 `toggle` 组件，这是一个可以对一组图片、颜色或文字等进行选择切换的组件，详细文档可查阅：[表单定义#toggle](../../developer-guide/form-schema.md#toggle)

## 2.22.1

### 表单定义 > 新增 `switch` 表单类型

在 2.22.1 中，我们为 FormKit 表单新增了 `switch` 组件，用于定义一个功能的开关，详细文档可查阅：[表单定义#switch](../../developer-guide/form-schema.md#switch)

## 2.22.0

### 表单定义 > 新增 Iconify 图标选择器

在 2.22.0 中，我们为 FormKit 表单提供了通用的图标选择器，基于 [Iconify](https://icon-sets.iconify.design/)，详细文档可查阅：[表单定义#Iconify](../../developer-guide/form-schema.md#iconify)

### 表单定义 > 新增 `array` 表单类型

在 2.22.0 中，我们为 FormKit 表单新增了 `array` 组件，用于定义一组数据，并计划使用 `array` 组件替换原有的 `repeater` 组件。详细文档可查阅：[表单定义#array](../../developer-guide/form-schema.md#array)

### 表单定义 > 重构 `attachment` 表单类型

在 Halo 2.22 中，我们重构了原有的 attachment 表单类型，支持了预览和直接上传文件，并将旧版的表单类型更名为了 [attachmentInput](../form-schema.md#attachmentinput)

### 文章 Finder API > 修改 `cursor(postName)` 返回结构

我们修改了文章 Finder API 中 `cursor(postName)` 方法的返回体结构，移除了 `current` 字段，并修改了 `previous` 和 `next` 字段类型为 `ListedPostVo`，并明确了上一篇文章是指发布时间较当前文章更早的文章，下一篇文章是指发布时间较当前文章更新的文章。详细文档可查阅：[文章 Finder API#cursor](./finder-apis/post.mdx#cursorpostname)。
