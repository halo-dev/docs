---
title: API 变更日志
description: 按 Halo 版本查阅插件服务端 API、UI 构建工具、表单组件和依赖升级等变更，识别兼容性影响并完成插件迁移
---

## 2.28.0

### 样式与设计变量 > 新增 `@halo-dev/design-tokens` 包

从 Halo 2.28.0 开始，新增 `@halo-dev/design-tokens` 包，为 Console、用户中心、编辑器和插件提供统一的 `--ui-*` 设计变量、语义化工具类和控件尺寸。插件构建时只引用变量名，取值由宿主在运行时注入；样式入口需引入 `@halo-dev/design-tokens/tailwind.css`（使用 UnoCSS 时添加对应 preset），不要引入宿主的 `tokens.css` 和 `base.css`。

行为变化：控件尺寸统一为 `xs`、`sm`、`md`、`lg`、`xl` 五档，`md` 的默认高度由 `36px` 调整为 `32px`，界面密度和部分组件外观会随之变化。`@halo-dev/components` 同时导出 `getContrastRatio(background, foreground)`，用于计算两段十六进制或不透明 OKLCH 颜色之间的 WCAG 对比度。详细说明请参考[样式与设计变量](./basics/ui/styles.md)。

### 统一弹层受控状态与 VActionBar 浮层识别

从 Halo 2.28.0 开始，`@halo-dev/components` 的弹层组件统一受控状态规则：`open`、`shown`、`visible` 等受控属性一旦传入（包括显式 `false`），组件的关闭与状态变更只发出 `update:*` 请求，不再自行修改显示状态。只传受控属性而不监听 `update:*` 的插件需要改用 `v-model:*` 或处理更新事件；`VModal` 和 `VDialog` 新增 `defaultVisible` 属性。

弹层组件同时在内容元素上提供 `data-halo-overlay` 标记，供 `VActionBar` 识别浮层并处理 Escape 优先级。详细说明请参考[VModal 弹窗](./api-reference/ui/base-components/modal.md)、[Dialog 确认对话框](./api-reference/ui/base-components/dialog.md)、[VDrawer 抽屉](./api-reference/ui/base-components/drawer.md)、[VDropdown 下拉菜单](./api-reference/ui/base-components/dropdown.md)、[VPopover 浮层](./api-reference/ui/base-components/popover.md)、[Tooltip 文字提示](./api-reference/ui/base-components/tooltip.md)和[VActionBar 批量操作栏](./api-reference/ui/base-components/action-bar.md)。

### 弹层遮罩点击与 body 浮层

从 Halo 2.28.0 开始，`VModal` 和模态 `VDrawer` 只响应自身遮罩上的点击，挂载到 `body` 的第三方浮层不会被误判为外部点击而关闭弹层；多个弹层叠加时也各自只响应自身遮罩。详细说明请参考 [VModal 弹窗](./api-reference/ui/base-components/modal.md)和 [VDrawer 抽屉](./api-reference/ui/base-components/drawer.md)。

### VModal 新增关闭控制、无障碍名称与 CSS 尺寸

从 Halo 2.28.0 开始，`VModal` 新增 `ariaLabel`、`closeOnEsc`、`showClose`、`closeLabel`、`beforeClose` 和 `unmountOnHide` 属性，`width` 和 `height` 也接受 CSS 长度字符串。行为变化：打开时初始焦点落在弹窗容器而非第一个可聚焦元素，弹窗自身的 `aria-*` 与 `role` 属性应用到内容元素。详细说明请参考 [VModal 弹窗](./api-reference/ui/base-components/modal.md)。

### 确认对话框支持尺寸、更多关闭控制与自定义内容

从 Halo 2.28.0 开始，`Dialog` 与 `VDialog` 新增 `size`、`width`、`icon`、`showClose`、`closeOnEsc`、`layerClosable` 属性和多个插槽，函数式调用返回 `{ close, destroy }` 并新增 `Dialog.destroyAll()`。行为变化：确认操作进行中不能关闭对话框，`onConfirm` 被 reject 时保持打开。详细说明请参考 [Dialog 确认对话框](./api-reference/ui/base-components/dialog.md)。

### 新增抽屉组件

从 Halo 2.28.0 开始，`@halo-dev/components` 新增 `VDrawer`，用于从屏幕边缘展开次级任务和上下文面板，支持四个方向、模态与非模态、内嵌样式和底部抽屉拖拽关闭；组件基于 Reka UI 的 Dialog 原语构建，`VModal` 保持不变。详细文档请参考[抽屉](./api-reference/ui/base-components/drawer.md)。

### 新增浮层组件

从 Halo 2.28.0 开始，`@halo-dev/components` 新增基于 Reka UI 的 `VPopover`，用于在触发元素旁展开包含表单或提示内容的浮动面板，支持受控打开状态、多种弹出位置和碰撞检测。详细文档请参考[浮层](./api-reference/ui/base-components/popover.md)。

### 下拉菜单改为 Reka UI 实现并支持键盘导航

从 Halo 2.28.0 开始，`VDropdown` 改为基于 Reka UI 的 DropdownMenu 实现，导出的组件、指令和类型保持不变，并补齐菜单语义、键盘导航、子菜单和 `checkable` 菜单项。行为变化：`triggers` 默认值由 `hover`、`focus` 改为 `["click"]`，`distance` 默认值由 0 改为 5；floating-vue 特有的 `theme`、`disabled` 属性和 `hover`、`focus` 触发方式不再生效。详细文档请参考[下拉菜单](./api-reference/ui/base-components/dropdown.md)。

### 文字提示改为 Reka UI 实现

从 Halo 2.28.0 开始，`VTooltipComponent` 和 `v-tooltip` 指令改为基于 Reka UI 的 Tooltip 实现，组件和指令的导出、插槽、方法与事件保持不变。行为变化：`distance` 默认值由 0 改为 5，`autoHide` 默认 `true`；`click`、`pointer`、`touch` 触发方式不再支持，需要点击展开的浮层请改用 `VPopover`，部分旧属性仅保留兼容但不再影响行为。详细文档请参考[文字提示](./api-reference/ui/base-components/tooltip.md)。

### Console 与用户中心固定 CSS 层序

从 Halo 2.28.0 开始，Console 和用户中心的 `<head>` 首个样式块固定声明 `@layer properties, theme, base, halo-plugins, components, utilities`，插件样式改为插入在这条声明之后。插件将样式输出到 `halo-plugins` 层后，可避免被宿主重置压制或覆盖宿主组件；未分层的插件仍优先于所有层。详细说明请参考[样式与设计变量](./basics/ui/styles.md)。

### 组件库内置文案跟随界面语言

从 Halo 2.28.0 开始，`@halo-dev/components` 的内置文案（分页、表格、确认框、抽屉、标签栏、筛选和日期选择等）跟随 Console 和用户中心的语言，不再固定为中文或英文。组件属性未显式传入文案时使用内置文案，传入时仍然优先。

### 按钮、标签和提示统一使用 color 属性

从 Halo 2.28.0 开始，`@halo-dev/components` 的 `VButton`、`VTag` 和 `VAlert` 统一使用 `color` 表示语义颜色，并新增 `outline` 等变体；`variant` 默认值改为按颜色决定，`VTag` 默认尺寸由 `sm` 改为 `md`。原有 `type`、`circle`、`ghost`、`theme` 等属性继续有效，同时传入时 `color` 优先，计划在 2.31 移除，开发模式下使用会输出警告。

`VTag` 自定义背景色改用 `customColor`；`VAvatar` 和 `VSegmentedControl` 的 `size` 扩展到 `xl`。详细说明请参考[按钮](./api-reference/ui/base-components/button.md)、[标签](./api-reference/ui/base-components/tag.md)、[提示](./api-reference/ui/base-components/alert.md)、[头像](./api-reference/ui/base-components/avatar.md)和[分段控制器](./api-reference/ui/base-components/segmented-control.md)。

### 按钮新增变体、形状、无障碍名称与自定义根元素

从 Halo 2.28.0 开始，`VButton` 新增 `variant`、`shape`、`label` 和 `as` 属性，仅含图标的按钮自动改为正方形布局。行为变化：`circle` 和 `ghost` 标记为废弃但仍可用；`VModal` 的 `actions` 插槽不再为裸 `<span>` 提供样式，插件应改用 `VButton`。详细说明请参考[按钮](./api-reference/ui/base-components/button.md)和 [VModal 弹窗](./api-reference/ui/base-components/modal.md)。

### 标签支持尺寸、语义色与交互状态

从 Halo 2.28.0 开始，`VTag` 新增 `size`、`variant`、`closable`、`disabled`、`clickable`、`checkable`、`maxWidth`、`color`、`dot` 等属性，支持单行省略、内置关闭按钮和交互状态。行为变化：标签默认不再显示手型光标和悬停效果，依赖点击标签跳转或筛选的插件需要显式设置 `clickable`；`styles` 已废弃，请改用原生 `style` 或 `customColor`。详细说明请参考[标签](./api-reference/ui/base-components/tag.md)。

### 新增徽标组件 VBadge

从 Halo 2.28.0 开始，`@halo-dev/components` 新增 `VBadge`，用于展示计数、短文本、状态点或图标徽标，支持独立显示或叠加在头像、按钮和图标上。详细说明请参考[徽标](./api-reference/ui/base-components/badge.md)。

### 提示组件改为柔和底色外观并新增描边变体

从 Halo 2.28.0 开始，`VAlert` 默认改为无边框的柔和底色外观，并新增 `variant="outline"` 描边变体；关闭按钮由 `div[role="button"]` 改为原生 `<button>` 并带有键盘焦点环。依赖旧边框或内部结构的自定义样式需要调整。详细说明请参考[提示](./api-reference/ui/base-components/alert.md)。

### 提示、加载、空状态与标签补充无障碍语义

从 Halo 2.28.0 开始，`VAlert`、`VLoading`、`VEmpty` 和 `VTag` 补充无障碍语义与键盘交互支持：新增 `role`、`live`、`label` 等属性和对应类型导出，默认播报级别按颜色或状态确定，并可显式覆盖或关闭；`VTag` 同时设置 `closable` 与 `clickable` 或 `checkable` 时会拆分交互按钮，避免按钮嵌套。详细说明请参考[提示](./api-reference/ui/base-components/alert.md)、[加载中](./api-reference/ui/base-components/loading.md)、[空状态](./api-reference/ui/base-components/empty.md)和[标签](./api-reference/ui/base-components/tag.md)。

### 状态点统一语义化颜色属性并新增尺寸和无障碍说明

从 Halo 2.28.0 开始，`VStatusDot` 使用 `color` 表示语义颜色，并新增 `size`、`label`、`title` 属性和 `customColor`。行为变化：原 `state` 继续有效但已废弃，计划在 2.31 移除，同时传入时 `color` 优先；预发布期间的 `processing` 状态已移除，进行中的操作请使用 `color="info"` 配合 `animate`。详细说明请参考[状态点](./api-reference/ui/base-components/status.md)。

### 轻提示组件重做并扩展 API

从 Halo 2.28.0 开始，`Toast` 基于 Reka UI 重做，所有提示共用一个顶部通知区域，并新增 `Toast.loading`、`Toast.promise`、`Toast.update`、`Toast.dismiss`、`Toast.clear` 及多项提示属性。原有 `Toast.success/info/warning/error` 签名和 `ToastInstance` 保持不变；`frozenOnHover` 保留但不再生效，`ToastInstance.vnode` 标记为废弃。详细说明请参考[轻提示](./api-reference/ui/base-components/toast.md)。

### 新增骨架屏组件

从 Halo 2.28.0 开始，`@halo-dev/components` 新增 `VSkeleton` 和 `VSkeletonText`，用于在数据加载时展示内容轮廓，支持多种形状、动画和文字占位。行为变化：`VPageHeader` 的加载骨架改用 `VSkeleton`，原 `--page-header-skeleton` 与 `--page-header-skeleton-highlight` 变量移除，需改用 `--v-skeleton-bg` 和 `--v-skeleton-highlight`。详细文档请参考[骨架屏](./api-reference/ui/base-components/skeleton.md)。

### 页头组件改为语义化结构并新增加载、吸顶与副标题

从 Halo 2.28.0 开始，`VPageHeader` 根元素由 `div` 改为 `<header>`、标题由 `h2` 改为 `h1`，并新增 `subtitle`、`sticky`、`bordered`、`loading`、`truncate` 属性和 `title`、`subtitle`、`tags` 插槽。行为变化：页头默认显示底部分隔线，依赖原标签层级选择器的自定义样式需要调整；页面内容区已有分隔线时可传 `:bordered="false"`。详细说明请参考[页头](./api-reference/ui/base-components/header.md)。

### 新增页面外壳组件 VPageShell

从 Halo 2.28.0 开始，`@halo-dev/components` 新增 `VPageShell`，用于统一页面的页头、内容间距与高度行为，支持 `header` 插槽以及 `fill`、`bleed` 属性；已有仅使用 `VPageHeader` 的页面不受影响。详细说明请参考[页面外壳](./api-reference/ui/base-components/page-shell.md)。

### 间距组件支持自定义间距与布局属性

从 Halo 2.28.0 开始，`VSpace` 新增 `justify`、`wrap`、`block`、`fill` 和 `as` 属性，`spacing` 支持自定义像素值或 `[水平, 垂直]` 数组，并新增 `xl`、`2xl` 预设；间距改为通过 CSS 变量设置，便于外部覆盖。不传这些属性时渲染结果与之前一致。详细说明请参考[间距](./api-reference/ui/base-components/space.md)。

### 描述列表新增布局与展示选项

从 Halo 2.28.0 开始，`VDescription` 新增 `columns`、`layout`、`size`、`bordered`、`hover` 等布局与展示属性，`VDescriptionItem` 新增 `span`、`labelWidth`、`align`、`emptyText` 属性；不传这些属性时渲染结果与之前一致。详细文档请参考[描述列表](./api-reference/ui/base-components/description.md)。

### 新增分段控件

从 Halo 2.28.0 开始，`@halo-dev/components` 新增 `VSegmentedControl`，用于在少量互斥选项之间切换，支持文字、图标、徽标、尺寸、水平或垂直排列及禁用状态，并提供单选组语义和方向键切换。详细文档请参考[分段控件](./api-reference/ui/base-components/segmented-control.md)。

### 选项卡支持图标、徽标、禁用状态与持久化面板

从 Halo 2.28.0 开始，`VTabItem` 新增 `icon`、`badge`、`disabled`、`ariaLabel` 和 `persistent` 属性，`VTabs` 与 `VTabbar` 新增 `flush` 属性，并补齐键盘交互与 ARIA 语义；原有用法不需要修改。详细说明请参考[选项卡](./api-reference/ui/base-components/tabs.md)。

### 选项卡与分段控件支持选项内容对齐

从 Halo 2.28.0 开始，`VTabs`、`VTabbar` 和 `VSegmentedControl` 新增 `itemAlign` 属性，用于统一对齐选项内部的图标、文字和徽标。垂直排列的默认对齐改为左对齐，需要保持原样时显式传入 `item-align="center"`。详细说明请参考[选项卡](./api-reference/ui/base-components/tabs.md)和[分段控件](./api-reference/ui/base-components/segmented-control.md)。

### 选项卡与分段控件的高度对齐，分段控件新增轨道内边距

从 Halo 2.28.0 开始，`VTabbar`、`VTabs` 的三种样式与 `VSegmentedControl` 在每个尺寸下使用相同的外框高度，依赖旧外框高度的布局会有 2～4px 的位移；`VSegmentedControl` 同时新增 `trackPadding` 属性。详细说明请参考[选项卡](./api-reference/ui/base-components/tabs.md)和[分段控件](./api-reference/ui/base-components/segmented-control.md)。

### UI 路由菜单支持手动展开子菜单

从 Halo 2.28.0 开始，插件路由的 `meta.menu` 新增 `manualExpand` 字段，设为 `true` 时单击菜单项只跳转、不展开子菜单；默认值为 `false`，行为不变。详细说明请参考[路由定义](./api-reference/ui/route.md)。

### 表单定义 > `array` 组件支持折叠面板模式

从 Halo 2.28.0 开始，表单定义中的 `array` 组件新增 `itemFormMode` 参数，默认值 `modal` 保持原有行为，设为 `accordion` 时条目改为在当前表单中以内联折叠面板展开编辑。详细说明请参考[表单定义#array](../form-schema.md#array)。

### AnnotationsForm 的自定义注解改为内联编辑

从 Halo 2.28.0 开始，`AnnotationsForm` 的自定义注解列表改用内联折叠面板编辑，不再弹出对话框；`handleSubmit()` 变为异步方法，调用方应改为 `await annotationsFormRef.value?.handleSubmit()`。详细说明请参考 [AnnotationsForm](./api-reference/ui/components/annotations-form.md)。

### 新增日期选择组件

从 Halo 2.28.0 开始，`@halo-dev/components` 新增日期、日期时间和日期范围选择组件及对应的筛选栏变体，值统一为普通字符串；表单 Schema 同步新增 `datepicker` 和 `datetimepicker` 输入类型。详细说明请参考[日期选择](./api-reference/ui/base-components/date-picker.md)和[表单定义 > datepicker](../form-schema.md#datepicker)。

### 日期选择与筛选栏支持禁用和只读状态

从 Halo 2.28.0 开始，日期选择下拉和筛选栏变体新增 `readonly` 属性，表单 Schema 的 `datepicker` 和 `datetimepicker` 也支持只读；`VFilterBar` 同步支持禁用筛选项和共享清除按钮状态控制。详细说明请参考[日期选择](./api-reference/ui/base-components/date-picker.md)和[筛选栏](./api-reference/ui/base-components/filter-bar.md)。

### 新增批量操作栏组件 VActionBar

从 Halo 2.28.0 开始，`@halo-dev/components` 新增 `VActionBar`，用于在选中列表条目后显示悬浮于页面底部的批量操作栏；`VListToolbar` 同步新增 `batchActionsPlacement` 与 `actionBarTeleportTo` 属性，可将批量操作改为显示在操作栏中。详细说明请参考[批量操作栏](./api-reference/ui/base-components/action-bar.md)和[列表工具栏](./api-reference/ui/base-components/list-toolbar.md)。

### 新增数据列表批量操作扩展点

从 Halo 2.28.0 开始，文章、单页面、评论、附件、用户、插件、主题和标签列表提供 `xxx:list:batch-operation:create` 扩展点，插件可在勾选多条数据后向批量操作区域追加自定义操作；回收站列表暂不支持。详细说明请参考[数据列表批量操作](./extension-points/ui/list-batch-operation-create.mdx)。

### 新增通用筛选栏与列表工具栏组件

从 Halo 2.28.0 开始，`@halo-dev/components` 新增 `VFilterBar`、`VFilterBarItem`、`useFilterBarEntry` 和 `VListToolbar`，用于组合筛选控件、统一收纳窄屏筛选并集中放置列表工具栏；`VFilterDropdown` 和 `VFilterDateRangeDropdown` 放入 `VFilterBar` 后自动注册为筛选项。详细文档请参考[筛选栏](./api-reference/ui/base-components/filter-bar.md)、[筛选下拉](./api-reference/ui/base-components/filter-dropdown.md)和[列表工具栏](./api-reference/ui/base-components/list-toolbar.md)。

### 筛选栏支持统计外部筛选数量并完善统一面板

从 Halo 2.28.0 开始，`VFilterBar` 新增 `externalFilterCount` 属性，用于把筛选栏之外生效的筛选条件计入 `activeCount`、角标和无障碍名称；禁用筛选项会同步到窄屏统一面板，无可显示筛选项时不再显示空的统一筛选按钮。详细说明请参考[筛选栏](./api-reference/ui/base-components/filter-bar.md)和[筛选下拉](./api-reference/ui/base-components/filter-dropdown.md)。

### 新增通用表格组件

从 Halo 2.28.0 开始，`@halo-dev/components` 新增 `VTable` 和 `createTableColumnHelper`，支持列定义、排序、行选择、展开行、多级表头、固定列、列宽调整和虚拟滚动；依赖已打包进组件库，无需额外安装。详细文档请参考[表格](./api-reference/ui/base-components/table.md)。

### 新增插件驱动的内容本地化扩展点与展示读取边界

从 Halo 2.28.0 开始，Core 提供内容本地化的只读展示边界：新增内容本地化扩展点与共享事件 `LocalizableResourceChangedEvent`，并提供 `resourcePresentationService` 与只读的 `ReactivePresentationExtensionClient` 用于公开读取；写入、Console 与内部流程继续使用 `ReactiveExtensionClient`。详细说明请参考[非 Extension 本地化数据源](./extension-points/server/localizable-data-source.md)、[扩展客户端](./api-reference/server/extension-client.md)和[设置获取器](./api-reference/server/setting-fetcher.md)。

### 公开 API 支持可选的 language 查询参数

从 Halo 2.28.0 开始，公开 API 的 `GET`、`HEAD` 接口以及公开搜索接口支持可选的 `language` 查询参数，用于按 BCP 47 语言标签返回对应展示结果；未启用本地化插件或解析失败时返回源内容。Console API 不受影响；Halo 商城版电商用户中心和小程序接口的 `language` 支持见[前台接口与交易流程](../shop/theme/storefront-api.md#内容语言)。详细说明请参考 [RESTful API 介绍](../restful-api/introduction.md#内容语言)。

### 搜索索引支持语言变体、按 Ref 刷新与 localizedOnly 选项

从 Halo 2.28.0 开始，搜索索引支持语言变体：`SearchEngine` 新增 `supportsLocalizedDocuments()`，`HaloDocumentsProvider` 新增 `fetchByRef(Ref)`，并新增共享事件 `HaloDocumentRefreshRequestEvent`；索引重建与刷新事件支持 `localizedOnly` 选项。详细说明请参考[搜索引擎](./extension-points/server/search-engine.md)和[搜索文档提供者](./extension-points/server/halo-documents-provider.md)。

### 索引支持语义版本和启动快照

从 Halo 2.28.0 开始，使用 `IndexSpecs.single()` 或 `IndexSpecs.multi()` 声明的索引支持 `.version(int)`（默认 `1`）；索引函数语义变化时必须递增版本，否则可能复用旧启动快照。Halo 与插件在重启、启停或升级时可以从索引快照恢复，无需提升 `spec.requires`。详细说明请参考[自定义模型 > 索引版本与启动快照](./api-reference/server/extension.md#index-version-and-snapshots)。

### 角色模板支持描述注解

从 Halo 2.28.0 开始，角色模板可以通过 `metadata.annotations` 中的 `rbac.authorization.halo.run/description`（服务端常量 `Role.DESCRIPTION_ANNO`）声明描述文本，控制台会按当前界面语言显示。详细说明请参考 [API 权限控制](./security/role-template.md)。

### 移除 openapi4j 依赖

从 Halo 2.28.0 开始，Halo 不再依赖已归档的 `org.openapi4j:openapi-schema-validator`，Extension Schema 校验改用 `com.networknt:json-schema-validator`，`run.halo.app:api` 不再传递引入 `org.openapi4j.*`。直接使用 `org.openapi4j.*` 的插件需要在 `build.gradle` 中自行声明依赖或迁移到其他校验库；该变更不改变 HTTP 接口和 Extension 数据格式，不要求提升 `spec.requires`。

## 2.27.0

### UI 构建工具移除旧入口，构建工具依赖改为可选

`@halo-dev/ui-plugin-bundler-kit@2.27.0` 移除了包根入口及 `HaloUIPluginBundlerKit`。原先从包根入口导入 `viteConfig` 或 `rsbuildConfig` 的项目，需要分别改为从 `@halo-dev/ui-plugin-bundler-kit/vite` 或 `@halo-dev/ui-plugin-bundler-kit/rsbuild` 导入；使用 `HaloUIPluginBundlerKit` 的旧项目需要迁移到对应预配置。具体步骤请参考 [UI 构建迁移](./basics/ui/build.mdx#migration)。

Vite、Rsbuild 及各自的 Vue 插件均改为可选 peer 依赖。升级时请显式安装所选构建工具及其 Vue 插件，无需安装另一套工具链。已有 IIFE 产物在 Halo 2.x 中仍可加载；此变更不要求提高插件或主题的 `spec.requires`。

### 移除旧缩略图扩展点

移除了自 2.22.0 起废弃的 `ThumbnailProvider` 接口及 `thumbnail-provider` 扩展点。仍使用旧接口的插件需要迁移到 `AttachmentHandler.getThumbnailLinks()`，并调整扩展注册，具体说明请参考[附件存储策略扩展点](./extension-points/server/attachment.md)。主题使用的缩略图 Finder 和 HTTP API 不受此变更影响。

## 2.26.0

### UI 构建工具新增独立入口

`@halo-dev/ui-plugin-bundler-kit@2.26.0` 新增 Vite 和 Rsbuild 专用入口。Vite 项目应从 `@halo-dev/ui-plugin-bundler-kit/vite` 导入 `viteConfig`，Rsbuild 项目应从 `@halo-dev/ui-plugin-bundler-kit/rsbuild` 导入 `rsbuildConfig`。包根入口中的同名导出仍可在 2.26.0 中使用，但已标记为过时，并计划在 2.27.0 中移除。迁移示例请参考 [UI 构建](./basics/ui/build.mdx)。

### UI 扩展支持 ESM 和异步分块

从 Halo 2.26.0 开始，插件和已激活主题的 Console / UC UI 扩展可以使用 ESM 构建和加载，并支持异步 JavaScript、CSS 和其他静态资源分块。Halo 2.x 会继续兼容已有的 IIFE 产物，无需为兼容新版本而重新构建旧插件。

将 `@halo-dev/ui-plugin-bundler-kit` 升级到 2.26.0 后，`viteConfig` 和 `rsbuildConfig` 默认根据 `plugin.yaml` 的 `spec.requires` 自动选择格式。简单的 `requires: ">=2.26.0"` 会选择 ESM；暂时无法迁移的项目可以显式设置 `format: "iife"`。默认 ESM preset 会为入口、启动样式和异步资源使用内容哈希文件名，`ui-plugin.json` 会记录实际启动资源路径；清单、入口、样式、分块和静态资源必须作为一个完整目录打包。详细文档请参考 [UI 构建](./basics/ui/build.mdx#output-format)。

ESM 插件可以从 Halo 共享运行时导入 Vue、Vue Router、Pinia、Axios、FormKit 和公开的 Halo UI 包，其他依赖默认保留在插件自己的构建产物中。共享包的完整列表、兼容性诊断和自定义配置边界请参考 [共享运行时依赖](./basics/ui/build.mdx#shared-runtime-dependencies)。

### 查询 UI provider 的注册状态

`@halo-dev/ui-shared@2.26.0` 新增 `stores.uiPlugins()`，用于查询插件或已激活主题的 UI provider 是否被发现、是否已经成功注册以及当前状态。它替代了 `window.PluginName` 和 `window.enabledUiPlugins` 等依赖 IIFE 全局变量的检测方式。详细文档请参考 [共享工具库 > uiPlugins](./api-reference/ui/shared.md#uiplugins)。

### 编辑器扩展支持注册快捷键描述

`@halo-dev/richtext-editor@2.26.0` 新增 `defineHaloKeyboardShortcuts()`，插件可以在 Tiptap 的 `addKeyboardShortcuts` 中同时注册快捷键命令和用户可见的描述，并通过 `shortcutId` 将同一条描述关联到工具栏、Slash Command 或悬浮菜单。详细文档请参考 [默认编辑器 > 快捷键扩展](./extension-points/ui/default-editor-extension-create.md#6-快捷键扩展)。

### 编辑器扩展支持声明运行期元数据

`@halo-dev/richtext-editor@2.26.0` 新增 `addHaloEditorMetadata()` 和 `createHaloEditorManifest()`。插件可以为 Tiptap Node、Mark 和 Extension 声明组件用法、属性、结构关系及 HTML 示例，并从最终 Editor 实例生成稳定的运行期 Manifest。详细文档请参考 [默认编辑器 > 编辑器扩展运行期元数据](./extension-points/ui/default-editor-extension-create.md#7-编辑器扩展运行期元数据)。

## 2.25.0

### 表单定义 > `select` 选项支持图标和描述

在 2.25.0 中，`select` 表单类型的选项对象新增了 `icon` 与 `description` 字段，可在下拉选项中展示图标和辅助说明；使用远程动态数据源时，也可以通过 `requestOption.iconField` 与 `requestOption.descriptionField` 映射响应字段。详细文档可查阅：[表单定义#select](../../developer-guide/form-schema.md#select)。

### 支持插件注册自定义 FormKit 输入组件

在 2.25.0 中，插件可以通过 UI 入口文件的 `formkit.inputs` 注册自定义 FormKit 输入组件，并在插件提供的 FormKit Schema 中通过 `$formkit` 使用。详细文档可查阅：[FormKit 扩展](./api-reference/ui/formkit.md)。

如果插件使用 `@formkit/vue` 创建 input definition，需要将 `@halo-dev/ui-plugin-bundler-kit` 升级到 2.25.0 或更高版本，并将 `plugin.yaml` 中的 `spec.requires` 提升到 `>=2.25.0`。

### 表单定义 > `secret` 表单类型新增 `descriptionPreset` 参数

在 2.25.0 中，`secret` 表单类型新增了 `descriptionPreset` 参数，用于在创建密钥时预填备注。详细文档可查阅：[表单定义#secret](../../developer-guide/form-schema.md#secret)。

## 2.23.0

### Spring Boot 依赖升级可能导致插件无法正常启动

在 2.23.0 中，我们升级了 Spring Boot 版本至 4.x，该版本包含一些破坏性更新，可能会导致插件无法正常启动，因此建议插件开发者尽快升级 Halo 依赖，`build.gradle` 修改示例如下：

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation platform('run.halo.tools.platform:plugin:2.23.0')
}

halo {
    version = '2.23.0'
}
```

`plugin.yaml` 中的 `spec.requires` 字段也需要提升至 `>=2.23.0`，示例如下：

```yaml
spec:
  requires: ">=2.23.0"
```

尝试构建并解决编译错误即可。如果使用了 Spring 相关的组件或者 API，请参考 [Spring Boot 4.x 的升级指南](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)进行适配。

### 表单定义 > Iconify 表单类型新增 `sizing` 参数

在 2.23.0 中，Iconify 表单类型默认不再显示图标大小选项，如果需要让用户设置图标大小，可以配置 `sizing` 参数，详细文档可查阅：[表单定义#Iconify](../../developer-guide/form-schema.md#iconify)

## 2.22.8

### 表单定义 > 新增 `toggle` 组件

在 2.22.8 中，我们为 FormKit 表单新增了 `toggle` 组件，这是一个可以对一组图片、颜色或文字等进行选择切换的组件，详细文档可查阅：[表单定义#toggle](../../developer-guide/form-schema.md#toggle)

## 2.22.5

### SpringDoc 依赖更新可能导致插件无法启动

在 2.22.5 中，我们更新了 SpringDoc 依赖至 [2.8.15](https://github.com/springdoc/springdoc-openapi/releases/tag/v2.8.15) 版本，该版本[修复](https://github.com/springdoc/springdoc-openapi/pull/3183)了 OpenAPI 文档生成中的一些问题（例如嵌套路由无须定义文档），且为破坏性更新，这可能会导致插件无法正常启动。

因此，建议插件开发者尽快升级 Halo 依赖，`build.gradle` 修改示例如下：

```groovy
dependencies {
    implementation platform('run.halo.tools.platform:plugin:2.22.5')

    ...
}
```

`plugin.yaml` 中的 `spec.requires` 字段也需要提升至 `>=2.22.5`，示例如下：

```yaml
spec:
  requires: ">=2.22.5"
```

尝试构建并解决编译错误即可。

## 2.22.1

### 表单定义 > 新增 `switch` 组件

在 2.22.1 中，我们为 FormKit 表单新增了 `switch` 组件，用于定义一个功能的开关，详细文档可查阅：[表单定义#switch](../../developer-guide/form-schema.md#switch)

## 2.22.0

### 自定义模型索引 API 更新

在 2.22.0 中，我们重构了自定义模型索引和查询 API，插件中直接使用索引 API 的代码建议进行以下调整：

1. 使用 `IndexSpecs.single(name, keyType)` 和 `IndexSpecs.multi(name, keyType)` 声明索引，替代 `IndexAttributeFactory.simpleAttribute()`、`IndexAttributeFactory.multiValueAttribute()` 和直接创建 `new IndexSpec()` 的旧写法。
2. 索引值类型不再局限于字符串，可以使用 `String`、`Boolean`、`Integer`、`Long`、`Instant` 等实现 `Comparable` 的类型。
3. 使用 `Queries` 创建 `FieldSelector` 查询条件，替代已过时的 `QueryFactory`。
4. `ReactiveExtensionClient` 和 `ExtensionClient` 新增了 `listAllNames`、`listTopNames`、`listNamesBy` 和 `countBy` 等查询方法，直接使用 `indexedQueryEngine()` 的方式已过时。

详细文档可查阅：[自定义模型使用索引](./api-reference/server/extension.md#using-indexes) 和 [ExtensionClient 查询](./api-reference/server/extension-client.md#query)。

### `@halo-dev/console-shared` 改名

从 Halo 2.11 支持个人中心以后，插件的 UI 项目能同时扩展 Console 和 UC，所以为了避免歧义，我们在 Halo 2.22 中将 UI 的 `@halo-dev/console-shared` 依赖更名为 `@halo-dev/ui-shared`，虽然在 Halo 中兼容了旧版依赖，但仍然推荐使用新版依赖，迁移方案：

```bash
pnpm uninstall @halo-dev/console-shared
pnpm install @halo-dev/ui-shared
```

然后在插件项目全局搜索 `@halo-dev/console-shared` 并替换为 `@halo-dev/ui-shared` 即可，同时需要将 `plugin.yaml` 的 `spec.requires` 字段修改为 `>=2.22.0`。

### `@halo-dev/ui-shared` 工具库

在 2.22.0 中，Halo 在 `@halo-dev/ui-shared` 包中提供一些常用工具，用于减少部分业务的开发工作量，目前提供：

1. `stores`
   1. `currentUser`：用于获取当前用户信息
   2. `globalInfo`：用于获取网站一些公开的信息，比如外部访问地址
2. utils
   1. `date`：时间日期格式化工具
   2. `permission`：用户权限检查工具
   3. `id`：uuid 生成工具
   4. `attachment`：附件相关工具，比如获取附件缩略图地址
3. events
   1. `core:plugin:configMap:updated`：用于监听插件配置变更

详细文档可查阅：[共享工具库](./api-reference/ui/shared.md)

### UI 扩展点 > 附件选择选项卡类型更新

在 2.22.0 中，我们为 `AttachmentLike` 复合类型添加了 `mediaType` 字段，用于区分文件类型，方便在插入到文章时显示正确的媒体类型，如不填写，所选择的文件将作为链接插入到编辑器，所以实现了此扩展点的插件都需要进行改动，具体步骤：

1. 升级依赖

   ```bash
   pnpm install @halo-dev/ui-shared@2.22.0
   ```

2. 提升 [plugin.yaml#spec.requires](./basics/manifest.md#字段详解) 版本为 `>=2.22.0`。
3. 按照[最新文档](./extension-points/ui/attachment-selector-create.md)修改插件代码

### 表单定义 > 新增 Iconify 图标选择器

在 2.22.0 中，我们为 FormKit 表单提供了通用的图标选择器，基于 [Iconify](https://icon-sets.iconify.design/)，详细文档可查阅：[表单定义#Iconify](../../developer-guide/form-schema.md#iconify)

### 表单定义 > 新增 `array` 组件

在 2.22.0 中，我们为 FormKit 表单新增了 `array` 组件，用于定义一组数据，并计划使用 `array` 组件替换原有的 `repeater` 组件。详细文档可查阅：[表单定义#array](../../developer-guide/form-schema.md#array)

### 编辑器 > BubbleMenu 扩展点改动

在 Halo 2.22.0 中，我们升级了编辑器的 Tiptap 版本至 3.x，由于 Tiptap 在 3.x 中做了一些破坏性更新且 Halo 也遵循其更新，因此如果插件扩展了编辑器，并使用了 BubbleMenu 扩展点，则需要根据以下方式进行更新升级。

1. 使用 `options` 代替 `tippyOptions`。

```diff
- tippyOptions: {
-  fixed: false,
- },
+ options: {
+  strategy:"absolute",
+ },
```

2. 使用 `getReferencedVirtualElement` 代替 `getRenderContainer`。

```diff
- getRenderContainer: (node: HTMLElement) => {
-   let container = node;
-   if (container.nodeName === "#text") {
-     container = node.parentElement as HTMLElement;
-   }
-   while (
-     container &&
-     container.classList &&
-    !container.classList.contains("column")
-   ) {
-     container = container.parentElement as HTMLElement;
-   }
-   return container;
- },
+ getReferencedVirtualElement() {
+  const editor = this.editor;
+   if (!editor) {
+     return null;
+   }
+  const parentNode = findParentNode(
+     (node) => node.type.name === Column.name
+   )(editor.state.selection);
+   if (parentNode) {
+     const domRect = posToDOMRect(
+       editor.view,
+       parentNode.pos,
+       parentNode.pos + parentNode.node.nodeSize
+     );
+     return {
+       getBoundingClientRect: () => domRect,
+       getClientRects: () => [domRect],
+     };
+   }
+   return null;
+ },
```

3. 移除 `defaultAnimation`。

```diff
- defaultAnimation: false,
```

此外，扩展其他 Node 中 `BubbleMenu` 的旧方式将会失效，例如 [编辑器超链接卡片](https://github.com/halo-sigs/plugin-editor-hyperlink-card/blob/dbec29e91fb22863b6baee03db8ae5509eded8e0/ui/src/editor/text-bubble-extension.ts) 扩展了 Text Node 的 `BubbleMenu`。 此版本中引入了 `extendsKey` 字段，用于扩展已有的 `BubbleMenu`。**需要已有的 `BubbleMenu` 设置了 PluginKey**。
用法如下：

```ts
Extension.create({
    name: "expandTextBubbleMenu",
    addOptions() {
      return {
        getBubbleMenu() {
          return {
            // 目标 BubbleMenu 的 PluginKey。当前版本会导出 Halo UI Editor 中的所有 PluginKey。
            extendsKey: TEXT_BUBBLE_MENU_KEY,
            items: [
              {
                priority: 10,
                // 具有同一个 key 的 items 将会被覆盖
                key: "textItem1",
                props: { title: "ExpandText" },
              },
            ],
          };
        },
      };
    },
  }),
```

有关 `BubbleMenu` 扩展的详细文档可查阅：[悬浮菜单扩展](./extension-points/ui/default-editor-extension-create.md#4-悬浮菜单扩展)

### 编辑器 > 新增 getDraggableMenuItems 扩展点

在 Halo 2.22.0 中，我们为编辑器增加了拖拽菜单的功能，同时支持插件动态扩展拖拽菜单。与此同时，旧的 `getDraggable` 扩展点被移除，取而代之的是 `getDraggableMenuItems` 扩展点。

可直接移除 `getDraggable` 扩展点，不再使用，也无需考虑兼容性问题。

关于 `getDraggableMenuItems` 扩展点的详细文档可查阅：[拖拽菜单扩展](./extension-points/ui/default-editor-extension-create.md#5-拖拽菜单扩展)

### 表单定义 > 重构 `attachment` 表单类型

在 Halo 2.22 中，我们重构了原有的 attachment 表单类型，支持了预览和直接上传文件，并将旧版的表单类型更名为了 [attachmentInput](../form-schema.md#attachmentinput)
