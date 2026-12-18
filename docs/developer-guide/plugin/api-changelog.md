---
title: API 变更日志
description: 按 Halo 版本查阅插件服务端 API、UI 构建工具、表单组件和依赖升级等变更，识别兼容性影响并完成插件迁移
---

## 2.28.0

### 新增插件驱动的内容本地化扩展点与展示读取边界

从 Halo 2.28.0 开始，Core 提供内容本地化的只读展示边界：新增单实例扩展点 `resource-localization-provider`（`ResourceLocalizationProvider`）、多实例扩展点 `localizable-data-source`（`LocalizableDataSource`）和单实例扩展点 `halo-document-variant-provider`（`HaloDocumentVariantProvider`），并新增共享事件 `LocalizableResourceChangedEvent`。插件可使用共享 Bean `resourcePresentationService`（`ResourcePresentationService`）展示 Extension、非 Extension 对象、设置与链接，或注入只读的 `ReactivePresentationExtensionClient`（`reactivePresentationExtensionClient`）进行公开读取；写入、Console 与内部流程继续使用 `ReactiveExtensionClient`。公开页面、站点/主题/插件设置及错误页会在已启用的公开本地化上下文中返回当前语言展示值，失败时回退源数据。详细说明请参考[内容本地化（多语言）](./interaction/content-localization.md)、[资源本地化提供者](./extension-points/server/resource-localization-provider.md)和[非 Extension 本地化数据源](./extension-points/server/localizable-data-source.md)。

### 公开 API 支持可选的 language 查询参数

从 Halo 2.28.0 开始，公开 API 的 `GET`、`HEAD` 接口以及公开搜索接口 `POST /apis/api.halo.run/v1alpha1/indices/-/search` 支持可选的 `language` 查询参数，用于请求 BCP 47 内容语言的展示结果。该参数通过已启用的 `ResourceLocalizationProvider` 解析，未启用本地化插件或解析失败时返回源内容；Console 与用户中心 API 不受影响。OpenAPI 文档与 `@halo-dev/api-client` 的公开 API 客户端已同步包含该可选参数。详细说明请参考[内容本地化（多语言）](./interaction/content-localization.md)。

### 搜索索引支持语言变体、按 Ref 刷新与 localizedOnly 选项

从 Halo 2.28.0 开始，`HaloDocument` 新增内部字段 `locale`、`sourceId` 和 `resourceRef`，`SearchOption` 新增内部字段 `locale`，`SearchEngine` 新增默认返回 `false` 的 `supportsLocalizedDocuments()` 方法，`HaloDocumentsProvider` 新增默认返回空的 `fetchByRef(Ref)` 方法。新增共享事件 `HaloDocumentRefreshRequestEvent`，`HaloDocumentRebuildRequestEvent` 与刷新事件均支持通过 `localizedOnly` 仅在支持语言文档的搜索引擎上执行。语言变体相关字段不参与 JSON 序列化，也不出现在公开 OpenAPI 中。详细说明请参考[搜索文档语言变体](./extension-points/server/halo-document-variant-provider.md)、[搜索引擎](./extension-points/server/search-engine.md)和[搜索文档提供者](./extension-points/server/halo-documents-provider.md)。

### 角色模板支持描述注解

从 Halo 2.28.0 开始，角色模板可以通过 `metadata.annotations` 中的 `rbac.authorization.halo.run/description` 声明描述文本，服务端常量见 `Role.DESCRIPTION_ANNO`。控制台会根据当前界面语言查找对应翻译，找不到时显示注解原文；未设置时不显示描述。角色管理和个人访问令牌的权限选择器也同步支持按模块分组折叠、全选/半选、关键词搜索以及依赖联动的自动勾选与取消。详细说明请参考 [API 权限控制](./security/role-template.md)。

### 统一弹层受控状态与 VActionBar 浮层识别

从 Halo 2.28.0 开始，`@halo-dev/components` 的弹层组件统一受控状态规则：`VPopover` 的 `open`、`VDropdown` 的 `shown`、`VModal` 与 `VDialog` 的 `visible`、`VTooltipComponent` 的 `shown` 一旦传入（包括显式 `false`）即视为受控，`VDrawer` 的 `visible` 与日期下拉的 `open` 沿用同样规则。受控模式下，用户关闭（含按 Esc、点击遮罩或外部）、确认与取消、选择菜单项、调用暴露的 `show()`、`hide()`、`close()` 以及 `beforeClose` 通过后都只发出 `update:*` 请求，不再自行修改显示状态；父组件不更新绑定或拒绝关闭时弹层保持原状态，也不触发 `close`。只传 `:visible`、`:open`、`:shown` 而不监听对应 `update:*` 事件的插件需要改用 `v-model:*` 或处理更新事件。非受控模式仍由组件自己维护状态。

`VModal` 和 `VDialog` 新增 `defaultVisible` 属性，`VDrawer` 原有的 `defaultVisible` 保持不变：它用于非受控模式的初始显示状态，传入 `visible` 时忽略；默认值分别为 `VModal` `true`、`VDialog` `false`、`VDrawer` `false`。`VDialog` 的 `visible` 默认值改为 `undefined`，函数式 `Dialog()` 行为不变。`VModal` 保留 200ms 退场动画窗口：受控模式下立即发出 `update:visible(false)`，父组件接受后经过该窗口隐藏或卸载并触发 `close`；非受控模式下 `update:visible(false)` 与 `close` 仍在退场动画结束后发出。`VModal` 与 `VDialog` 会合并重复的同步关闭请求。`VDrawer` 在 `layerClosable` 为 `false` 时点击模态遮罩会给出与 `VModal`、`VDialog` 一致的轻微缩放反馈。为避免破坏已有调用方，各组件保留原有的 `mountToBody`、`unmountOnHide` 和 `layerClosable` 默认值。日期下拉只在真正关闭时重置草稿。

弹层组件在内容元素上暴露 `data-halo-overlay` 标记（`popover`、`dropdown`、`modal`、`dialog`、`drawer`），Console 命令面板同样带有 `dialog` 标记。`VActionBar` 通过该标记、Reka UI 的 `role="dialog"`/`"alertdialog"` 与 `data-state="open"` 判断浮层，同时兼容旧的 class 和 `data-testid`。第三方 Reka UI Dialog 内的 `VActionBar` 如需自行处理 Escape，应给 `DialogContent` 加上 `data-halo-overlay="modal"` 或使用 `.modal-content`；未标记的对话框会阻止操作栏处理 Escape，避免一次按键同时关闭两层。详细说明请参考[VModal 弹窗](./api-reference/ui/base-components/modal.md)、[Dialog 确认对话框](./api-reference/ui/base-components/dialog.md)、[VDrawer 抽屉](./api-reference/ui/base-components/drawer.md)、[VDropdown 下拉菜单](./api-reference/ui/base-components/dropdown.md)、[VPopover 浮层](./api-reference/ui/base-components/popover.md)、[Tooltip 文字提示](./api-reference/ui/base-components/tooltip.md)和[VActionBar 批量操作栏](./api-reference/ui/base-components/action-bar.md)。

### 弹层遮罩点击与 body 浮层

从 Halo 2.28.0 开始，`VModal` 和模态 `VDrawer` 只在点击自身遮罩时按遮罩点击处理：挂载到 `body` 的第三方浮层（例如表情选择器）在弹层打开时仍能接收指针事件，不会被当作外部点击而关闭弹层；多个弹层叠加时，每个弹层也只响应自己遮罩上的点击。非模态 `VDrawer` 仍按 `layerClosable` 处理点击面板外。相关说明见 [VModal 弹窗](./api-reference/ui/base-components/modal.md)和 [VDrawer 抽屉](./api-reference/ui/base-components/drawer.md)。

### 统一设计变量与语义化样式接口

从 Halo 2.28.0 开始，Console、用户中心、编辑器和插件共用 `@halo-dev/design-tokens` 提供的一套设计变量：语义化的 `--ui-*` CSS 变量、对应的 Tailwind/UnoCSS 工具类，以及统一的圆角、字体、阴影和控件尺寸。插件在构建时只引用变量名，具体取值由宿主在运行时注入，因此覆盖变量即可调整外观，不需要重新构建。

插件需要在自己的样式入口引入 `@halo-dev/design-tokens/tailwind.css`，不要引入由宿主提供的 `tokens.css` 和 `base.css`；使用 UnoCSS 时应添加 `@halo-dev/design-tokens/unocss` preset，使用 `presetWind4` 时传入 `{ preset: "wind4" }` 切换到对应的主题键映射，两种映射生成相同的工具类名称。UnoCSS 的 `dark` 变体需要指向 `[data-theme="dark"]`，否则 `dark:` 不会匹配宿主主题。语义色统一为 `primary`、`neutral`、`danger`、`success`、`warning`、`info` 六种，实心背景需要显式配对 `*-foreground`，浅色背景上的文字使用 `*-strong`。`gray`、`green`、`red` 等灰阶与调色板别名在 2.28.0 发布前已移除：`bg-gray-100` 等工具类现在回退到 Tailwind 自带的静态调色板，行为和 2.27 一致，不再跟随主题。焦点环默认跟随 `primary`，`*-strong` 和链接色改为在 OKLCH 空间内限制语义色亮度派生，保留色相和彩度（浅色外观亮度上限 `0.58`，深色外观亮度下限 `0.76`）；控件与标签的图标文字间距使用 `gap-control-gap-*`、`gap-tag-gap-*`，页面内边距使用 `px-page-inline`、`py-page-block`；禁用态统一使用 `disabled:opacity-disabled`（默认 `0.5`，可通过 `--ui-opacity-disabled` 调整）；中性表面的悬停、选中和按下改为由高级变量 `--ui-color-mix` 按透明度统一派生，浅色外观为 3%、5%、7%，深色外观为 4%、6%、8%，用 `bg-surface-hover`、`bg-surface-selected`、`bg-surface-pressed` 区分，开发期间短暂的 `surface-hover-subtle`、`surface-hover-strong`、`surface-pressed-strong` 已在发布前移除。`@halo-dev/components` 同时导出 `getContrastRatio(background, foreground)`，用于计算两段十六进制或不透明 OKLCH 颜色之间的 WCAG 对比度，适合处理用户自定义颜色这类无法使用主题变量的场景。

控件尺寸统一为 `xs`、`sm`、`md`、`lg`、`xl` 五档，`md` 默认高度由 `36px` 调整为 `32px`，按钮、输入框和选择器在同一档位下高度一致；标签使用更紧凑的五档尺寸。界面密度和部分组件的视觉表现会因此变化。详细说明请参考[样式与设计变量](./basics/ui/styles.md)。

### 按钮、标签和提示统一使用 color 属性

从 Halo 2.28.0 开始，`@halo-dev/components` 的 `VButton`、`VTag` 和 `VAlert` 统一使用 `color` 表示语义颜色，接受 `primary`、`neutral`、`danger`、`success`、`warning`、`info`。`VButton` 的 `variant` 新增 `outline`，`VTag` 的 `variant` 新增 `outline`，颜色与变体的默认值改为按 `color` 决定：`neutral` 使用 `outline`，其他颜色使用 `solid`。

行为变化：`variant` 的默认值不再固定为 `solid`，而是按颜色决定；`VTag` 的默认尺寸由 `sm` 改为 `md`，已有标签会略微变大。原有的 `VButton` 的 `type`、`circle`、`ghost` 和 `VTag`、`VAlert` 的 `theme`、`type` 继续有效，同时传入时 `color` 优先，`default` 和 `secondary` 映射为 `neutral`，`error` 映射为 `danger`。这些旧属性计划在 2.31 移除，开发模式下使用会输出警告。`VTag` 的自定义背景色改用 `customColor`，`color` 传入 CSS 颜色时仍按 `customColor` 处理。

`VAvatar` 和 `VSegmentedControl` 的 `size` 同步扩展到 `xl`（`VSegmentedControl` 同时新增 `lg`）。详细说明请参考[按钮](./api-reference/ui/base-components/button.md)、[标签](./api-reference/ui/base-components/tag.md)、[提示](./api-reference/ui/base-components/alert.md)、[头像](./api-reference/ui/base-components/avatar.md)和[分段控制器](./api-reference/ui/base-components/segmented-control.md)。

### 提示组件改为柔和底色外观并新增描边变体

从 Halo 2.28.0 开始，`@halo-dev/components` 的 `VAlert` 新增 `variant`（`soft`、`outline`），默认 `soft`：使用对应语义色的浅色背景，不再显示整圈边框；`outline` 使用常规背景加 1px 语义色描边，适合需要与页面内容区分、但又不希望过重的提示。同时调整了图标尺寸、标题与描述的层级关系以及操作区间距，关闭按钮由 `div[role="button"]` 改为原生 `<button>`，并带有可见的键盘焦点环。

行为变化：默认外观由带边框的提示块变为无边框的柔和底色，依赖旧边框或内部结构的自定义样式需要调整；属性、插槽和 `close` 事件保持兼容，`type` 仍可用，同时传入时 `color` 优先。详细说明请参考[提示](./api-reference/ui/base-components/alert.md)。

### 提示、加载、空状态与标签补充无障碍语义

从 Halo 2.28.0 开始，`@halo-dev/components` 为 `VAlert`、`VLoading`、`VEmpty` 和 `VTag` 补充无障碍语义与键盘交互支持。

`VAlert` 新增 `role` 和 `live` 属性：`danger` 和 `warning`（包括旧的 `type="error"` 别名）默认使用 `role="alert"` 和 `aria-live="assertive"`，其他颜色默认使用 `role="status"` 和 `aria-live="polite"`。可以显式覆盖默认值，设置 `role="none"` 或 `live="off"` 可关闭播报；同时导出 `AlertRole` 和 `AlertLive` 类型。

`VLoading` 新增 `label`、`role` 和 `live` 属性：根元素默认使用 `role="status"` 和 `aria-live="polite"`，无障碍名称默认使用内置本地化文案（随界面语言显示「加载中」等），旋转图标对读屏软件隐藏。`role="none"` 或 `role="presentation"` 视为纯装饰，不输出 `aria-label` 并默认关闭播报。

`VEmpty` 新增 `role` 和 `live` 属性，默认仍为 `role="status"` 和 `aria-live="polite"`；`role="alert"` 时默认立即播报，`role="none"` 时默认关闭播报，显式 `live` 优先。同时导出 `EmptyRole` 和 `EmptyLive` 类型。

`VTag` 在同时设置 `closable` 与 `clickable` 或 `checkable` 时，将可交互触发器和关闭按钮拆分为两个同级按钮，避免把按钮嵌套在 `role="button"` 内；`Enter`/空格激活、`aria-pressed`、`aria-disabled`、提示与键盘焦点环保持一致，其他用法不受影响。

详细说明请参考[提示](./api-reference/ui/base-components/alert.md)、[加载中](./api-reference/ui/base-components/loading.md)、[空状态](./api-reference/ui/base-components/empty.md)和[标签](./api-reference/ui/base-components/tag.md)。

### Console 与用户中心固定 CSS 层序

从 Halo 2.28.0 开始，Console 和用户中心的 `<head>` 首个样式块固定声明 `@layer properties, theme, base, halo-plugins, components, utilities`，插件样式改为插入在这条声明之后。插件把样式输出到 `halo-plugins` 层后，不再被宿主的基础重置压制，也不会覆盖宿主的组件和原子类；未输出到层的插件仍然优先于所有层，行为保持不变。已有插件按[样式与设计变量](./basics/ui/styles.md)调整一次即可获得隔离。

### 新增批量操作栏组件 VActionBar

从 Halo 2.28.0 开始，`@halo-dev/components` 提供 `VActionBar`，用于在选中列表条目后显示悬浮在页面底部的批量操作栏。默认插槽放置操作按钮，`count` 和 `allSelected` 控制左侧的选中数量与全选切换，`summary` 插槽可以替换左侧内容；`close` 事件在点击关闭按钮或按 `Escape` 时触发，`toggle-select-all` 在全选切换时触发。`teleportTo` 可以改变挂载目标，列表位于弹窗内时指向弹窗内容即可让操作栏留在该弹窗的焦点范围内，此时 `contained` 默认为 `true`；`hideOnModal` 控制有弹窗打开时是否隐藏操作栏。

`VListToolbar` 同时新增 `batchActionsPlacement` 与 `actionBarTeleportTo` 属性，以及 `clear-selection` 事件：把 `batchActionsPlacement` 设为 `action-bar` 后，选中条目时保留搜索和筛选，批量操作改为显示在 `VActionBar` 中。`ListToolbarAction` 新增 `variant` 和 `icon` 字段。默认值仍为 `inline`，原有用法不需要修改。详细说明请参考[批量操作栏](./api-reference/ui/base-components/action-bar.md)和[列表工具栏](./api-reference/ui/base-components/list-toolbar.md)。

### 新增数据列表批量操作扩展点

从 Halo 2.28.0 开始，文章、单页面、评论、附件、用户、插件、主题和标签列表提供 `xxx:list:batch-operation:create` 扩展点，插件可以在勾选多条数据后向批量操作区域追加自定义操作。provider 可以同步或异步返回操作，返回的操作追加在内置批量操作之后并按 `priority` 升序排列，`hidden` 与 `permissions` 控制是否显示，单个插件出错不影响其他插件；`BatchOperationContext` 提供当前页选中项、刷新列表和清空选择。回收站列表暂不支持该扩展点。详细说明请参考[数据列表批量操作](./extension-points/ui/list-batch-operation-create.md)。

### UI 路由菜单支持手动展开子菜单

从 Halo 2.28.0 开始，插件路由的 `meta.menu` 新增 `manualExpand` 字段，用于让单击菜单项时只跳转、不展开子菜单。设置为 `true` 时，单击菜单项会跳转到该菜单项自身的页面，不会展开或收起子菜单，子菜单可以通过右侧的展开按钮或双击菜单项标题切换；进入其子路由时子菜单仍会自动展开。默认值为 `false`，未设置该字段的菜单保持原有行为。详细说明请参考[路由定义](./api-reference/ui/route.md)。

### 表单定义 > `array` 组件支持折叠面板模式

从 Halo 2.28.0 开始，表单定义中的 `array` 组件新增 `itemFormMode` 参数，用于选择条目子表单的展示方式：默认值 `modal` 保持原有行为，点击条目打开弹窗编辑；设为 `accordion` 时改为在当前表单中以内联折叠面板逐个展开条目，支持拖拽排序、新增、编辑、取消和删除，校验信息显示在展开的条目内。两种模式的数据结构和校验规则一致，未设置该参数的表单不受影响。详细说明请参考[表单定义#array](../form-schema.md#array)。

### AnnotationsForm 的自定义注解改为内联编辑

从 Halo 2.28.0 开始，`AnnotationsForm` 的自定义注解列表使用 `array` 组件的折叠面板模式，直接在表单中展开编辑，不再弹出对话框。`handleSubmit()` 变为异步方法：它会等待两个子表单提交完成，并先提交尚未保存的注解条目，因此调用方应改为 `await annotationsFormRef.value?.handleSubmit()`，不再需要额外等待 `nextTick`。校验失败时 `customFormInvalid` 与 `specFormInvalid` 的用法保持不变。详细说明请参考 [AnnotationsForm](./api-reference/ui/components/annotations-form.md)。

### 标签支持尺寸、语义色与交互状态

从 Halo 2.28.0 开始，`@halo-dev/components` 的 `VTag` 新增 `size`（`sm`、`md`、`lg`）、`variant`（`solid`、`soft`），`theme` 新增 `success`、`warning`、`info` 三个取值，并新增 `closable`、`disabled`、`clickable`、`checkable`（配合 `v-model:checked` 或 `defaultChecked`）、`maxWidth`、`title`、`color` 属性。标签改为单行显示，超过 `maxWidth`（默认 `12rem`）或父容器可用宽度时以省略号截断，悬浮被截断的标签时显示完整内容；图标和关闭按钮随尺寸自动缩放，`closable` 提供内置关闭按钮，不再需要手动拼接 `rightIcon`。此外新增 `dot` 属性，在标签文字前显示一个跟随标签主题色的状态圆点。

行为变化：默认不再显示手型光标和悬停效果，只有设置了 `clickable` 或 `checkable` 的标签才显示指针、可聚焦并响应 `Enter` 和空格；此前依赖点击标签跳转或筛选的插件需要显式设置 `clickable`。`theme`、`rounded` 和 `rightIcon` 插槽保持不变，`styles` 标记为废弃，请改用原生 `style` 属性或 `customColor`。同时修正了主色标签的文字对比度。详细说明请参考[标签](./api-reference/ui/base-components/tag.md)。

### 新增徽标组件 VBadge

从 Halo 2.28.0 开始，`@halo-dev/components` 提供 `VBadge`，用于展示计数、短文本、状态点或图标徽标。不传默认插槽时独立显示，传入默认插槽时叠加在被包裹元素的右上角，适合放在头像、按钮或图标上。`count` 大于 `max`（默认 `99`）时显示为 `99+`，完整数值保留给读屏软件；计数为 `0` 时默认隐藏，`showZero` 可以强制显示。`color` 支持 `primary`、`neutral`、`success`、`warning`、`info`、`danger`，`variant` 支持 `solid`、`soft`、`outline`，`size` 支持 `xs`、`sm`、`md`，另有 `dot`、`rounded` 和叠加场景使用的 `ring`。`VTabbar` 和 `VSegmentedControl` 的 `badge` 字段类型与用法保持不变，只是渲染改为使用该组件。详细说明请参考[徽标](./api-reference/ui/base-components/badge.md)。

### VModal 新增关闭控制、无障碍名称与 CSS 尺寸

从 Halo 2.28.0 开始，`@halo-dev/components` 的 `VModal` 新增 `ariaLabel`、`closeOnEsc`、`showClose`、`closeLabel`、`beforeClose` 和 `unmountOnHide` 属性：可以隐藏内置关闭按钮或禁止 Esc 关闭，用 `closeLabel` 改写关闭按钮的无障碍名称，用 `ariaLabel` 为没有可见标题的弹窗提供无障碍名称，用异步 `beforeClose` 拦截关闭。`width` 和 `height` 现在也接受 CSS 长度字符串，例如 `calc(100vh - 12rem)`；数字仍按像素处理。

原有属性、插槽、`close` 事件和 `close()` 方法保持不变，已有用法无需修改，但有两处行为差异：打开时初始焦点落在弹窗容器而不是第一个可聚焦元素，而且弹窗自身的 `aria-*` 与 `role` 属性会应用到内容元素。同时修复了弹窗内滚动条溢出圆角的问题。详细说明请参考 [VModal 弹窗](./api-reference/ui/base-components/modal.md)。

### 页头组件改为语义化结构并新增加载、吸顶与副标题

从 Halo 2.28.0 开始，`@halo-dev/components` 的 `VPageHeader` 根元素由 `div` 改为 `<header>`，标题由 `h2` 改为 `h1`；新增 `subtitle`、`sticky`、`bordered`、`loading`、`truncate` 属性和 `title`、`subtitle`、`tags` 插槽。`loading` 用骨架替换标题并在操作区域上设置 `inert`；`sticky` 吸附在所在滚动区域的顶部（文档窗口、iframe 或最近的滚动祖先容器），开始吸附后显示阴影；`bordered` 默认为 `true`，页头默认带一条柔和的底部分隔线，设置 `sticky` 时也始终显示；`truncate` 默认为 `true`，标题和副标题保持单行省略，传 `false` 时换行。

已有的 `title`、`#icon`、`#actions` 用法保持不变，但页头现在默认显示底部分隔线；页面内容区自己已经提供分隔线时（例如全屏编辑器），传 `:bordered="false"` 关闭，避免出现两条相邻的分隔线。操作区域在 640px 以下会移到标题下方单独一行。由于标题语义从 `h2` 变为 `h1`，依赖原标签层级选择器的自定义样式需要调整。详细说明请参考[页头](./api-reference/ui/base-components/header.md)。

### 新增页面外壳组件 VPageShell

从 Halo 2.28.0 开始，`@halo-dev/components` 提供 `VPageShell`，用于统一页面的页头、内容间距与高度行为：`header` 插槽放置 `VPageHeader`，默认插槽放置页面内容；`fill` 让页面占满外层布局提供的可用高度，`bleed` 去掉内容区域的页面内边距。Console 和用户中心的页面已改用该组件，常规页面在小于 768px 时使用 12px 页面边距，768px 及以上使用 16px。

已有仅使用 `VPageHeader` 的插件页面不受影响，可以继续使用，也可以改为 `VPageShell` 包裹以获得统一的页面边距。详细说明请参考[页面外壳](./api-reference/ui/base-components/page-shell.md)。

### 状态点新增进行中与信息状态、尺寸和无障碍说明

从 Halo 2.28.0 开始，`@halo-dev/components` 的 `VStatusDot` 新增 `info` 与 `processing` 两种状态，其中 `processing` 自动带呼吸动画；新增 `size`（`sm`、`md`）、`color`、`label` 和 `title` 属性。`color` 通过 `--status-dot-color` 变量覆盖状态颜色，自定义主题可以在外层覆盖同一变量；`label` 同时作为无障碍名称和悬停提示，仅在没有可见文字时输出到 DOM。

行为变化：圆点本身改为对辅助技术隐藏（`aria-hidden`），状态需要由可见文字、`label` 或调用方的 `v-tooltip` 传达；警告状态的颜色提高了对比度；动画遵循系统的「减弱动态效果」设置。原先用 `success` 加 `animate` 表示「进行中」的写法仍然可用，建议改用语义更准确的 `processing`。详细说明请参考[状态点](./api-reference/ui/base-components/status.md)。

### 间距组件支持自定义间距与布局属性

从 Halo 2.28.0 开始，`@halo-dev/components` 的 `VSpace` 新增 `justify`、`wrap`、`block`、`fill` 和 `as` 属性；`spacing` 现在也接受自定义像素数字或 `[水平, 垂直]` 数组，并新增 `xl`（24 像素）和 `2xl`（32 像素）两个预设；`align` 新增 `baseline`。间距改为通过 `--v-space-gap-x` 和 `--v-space-gap-y` 两个 CSS 变量设置，在外部覆盖间距时不再需要 `!important`。默认值与已有的类名保持不变，不传这些属性时渲染结果与之前一致。详细说明请参考[间距](./api-reference/ui/base-components/space.md)。

### 轻提示组件重做并扩展 API

从 Halo 2.28.0 开始，`@halo-dev/components` 的 `Toast` 基于 Reka UI 重做，所有提示共用一个通知区域：多条提示依次堆叠、不再互相遮挡，按内容收缩宽度并在窄屏换行；类型和内容相同的提示会合并并显示重复次数；同时最多显示 5 条，超出时关闭最旧的一条。自动关闭会在鼠标悬停、键盘焦点进入通知区域或窗口失去焦点时暂停，离开后按剩余时间继续；错误提示会被读屏软件立即播报；按 `F8` 可把焦点移到通知区域，按 `Esc` 或向右滑动可关闭提示。通知区域固定在顶部居中；显示时长、同时条数上限和快捷键为固定行为，单条提示的时长仍可通过 `duration` 设置。

公开 API 只做新增，不替换原有用法：新增 `Toast.loading`、`Toast.promise`、`Toast.update`、`Toast.dismiss` 和 `Toast.clear`，以及 `title`、`icon`、`action`、`customClass`、`key`、`grouping`、`status`、`count` 属性。原有 `Toast.success/info/warning/error(content, props?)` 签名和 `ToastInstance` 保持不变，已有调用无需修改。`duration` 传 `0` 或负数时不自动关闭；`frozenOnHover` 保留但不再生效，现在始终在悬停或聚焦时暂停倒计时；`ToastInstance.vnode` 标记为废弃。详细说明请参考[轻提示](./api-reference/ui/base-components/toast.md)。

### 按钮新增变体、形状、无障碍名称与自定义根元素

从 Halo 2.28.0 开始，`@halo-dev/components` 的 `VButton` 新增 `variant`（`solid`、`soft`、`ghost`）、`shape`（`default`、`circle`、`round`）、`label` 和 `as` 属性。`label` 同时用作无障碍名称和悬停提示；`as` 可以把按钮渲染为链接等其他元素，此时不渲染 `type`，禁用状态改用 `aria-disabled` 并阻止点击。`circle` 和 `ghost` 标记为废弃但继续可用，且优先级高于 `shape` 和 `variant`。

仅含图标的按钮（只有 `icon` 插槽或加载状态、没有文本内容）自动改为正方形布局并去掉左右内边距，开发环境下缺少无障碍名称时会输出警告。同时 `VModal` 的 `actions` 插槽不再为裸 `<span>` 元素提供样式，也不再在悬停头部时隐藏操作项，插件应改用 `VButton`，否则操作项会失去按钮外观。详细说明请参考[按钮](./api-reference/ui/base-components/button.md)和[VModal 弹窗](./api-reference/ui/base-components/modal.md)。

### 确认对话框支持尺寸、更多关闭控制与自定义内容

从 Halo 2.28.0 开始，`@halo-dev/components` 的 `Dialog` 与 `VDialog` 新增 `size`（`sm`、`md`、`lg`）、`width`、`icon`、`showClose`、`closeOnEsc`、`layerClosable` 属性，`VDialog` 提供 `default`、`icon`、`description`、`footer` 插槽。函数式调用现在返回 `{ close, destroy }` 实例，并新增 `Dialog.destroyAll()`。

行为变化：确认操作进行中（`onConfirm` 返回的 Promise 未结束时）不能再通过 Esc、遮罩、取消按钮或关闭按钮关闭对话框；`onConfirm` 被 reject 时对话框保持打开，方便用户重试；`onCancel` 不会在程序调用 `close()` 时触发。已有的属性和函数式用法保持兼容。详细说明请参考[Dialog 确认对话框](./api-reference/ui/base-components/dialog.md)。

### 选项卡支持图标、徽标、禁用状态与持久化面板

从 Halo 2.28.0 开始，`@halo-dev/components` 的 `VTabItem` 新增 `icon`、`badge`、`disabled`、`ariaLabel` 和 `persistent` 属性，`VTabs` 与 `VTabbar` 新增 `flush` 属性，用于卡片头部的贴边全宽形态；`VTabbar` 的 `items` 现在直接接受带这些字段的对象。同时补齐了选项卡的键盘交互与 ARIA 语义，标签溢出时改为横向手势滚动、普通垂直滚轮仍然滚动页面。

原有用法不需要修改，默认渲染保持不变。详细说明请参考[选项卡](./api-reference/ui/base-components/tabs.md)。

### 选项卡与分段控件支持选项内容对齐

从 Halo 2.28.0 开始，`@halo-dev/components` 的 `VTabs`、`VTabbar` 和 `VSegmentedControl` 新增 `itemAlign` 属性（`start`、`center`、`end`），用于统一对齐每个标签或选项内部的图标、文字和徽标，并导出 `TabsItemAlign` 与 `SegmentedControlItemAlign` 两个类型。

默认值随排列方向变化：水平方向的标签栏和分段控件保持居中，`direction="column"` 的标签栏与 `orientation="vertical"` 的分段控件改为左对齐。此前垂直排列的内容居中且两侧留白不均，需要保持原样时显式传入 `item-align="center"`。`centered` 仍然控制整条标签栏在容器中的位置，与 `itemAlign` 相互独立。详细说明请参考[选项卡](./api-reference/ui/base-components/tabs.md)和[分段控件](./api-reference/ui/base-components/segmented-control.md)。

### 选项卡与分段控件的高度对齐，分段控件新增轨道内边距

从 Halo 2.28.0 开始，`VTabbar`、`VTabs` 的三种样式与 `VSegmentedControl` 在每个尺寸下使用相同的外框高度（控件高度加 4px）：`default` 样式补上了标签上方缺失的留白，`outline` 样式与分段控件一样在轨道四周留出相同的内边距，内部胶囊相应变小。依赖旧外框高度的布局会有 2～4px 的位移。

`VSegmentedControl` 同时新增 `trackPadding` 属性，以像素为单位设置轨道内边距，默认值随尺寸为 `xs` 2px、`sm` 3px、`md` 4px，负值按 0 处理。胶囊高度由轨道高度减去两侧内边距得出，调整内边距不会改变控件的外框高度。详细说明请参考[选项卡](./api-reference/ui/base-components/tabs.md)和[分段控件](./api-reference/ui/base-components/segmented-control.md)。

### 描述列表新增布局与展示选项

从 Halo 2.28.0 开始，`@halo-dev/components` 的 `VDescription` 新增 `columns`、`layout`、`size`、`bordered`、`title`、`divider`、`hover`、`separator`、`emptyText`、`labelWidth` 和 `align` 属性，`VDescriptionItem` 新增 `span`、`labelWidth`、`align`、`emptyText` 属性，`label` 变为可选。不传这些属性时渲染结果与之前一致，已有用法无需修改。同时修复了横向布局在大屏下内容区留白和长链接撑破单元格的问题。详细文档请参考[描述列表](./api-reference/ui/base-components/description.md)。

### 移除 openapi4j 依赖

从 Halo 2.28.0 开始，Halo 不再依赖已归档的 `org.openapi4j:openapi-schema-validator`（该库自 2021 年起不再维护，且仅支持 Jackson 2），Extension Schema 校验改用 `com.networknt:json-schema-validator`。因此 `run.halo.app:api` 不再传递引入 `org.openapi4j.*`。

如果插件直接使用了 `org.openapi4j.*`，需要在 `build.gradle` 中自行声明依赖和版本，或迁移到其他 OpenAPI / JSON Schema 校验库。仅通过 Extension API 读写数据的插件不受影响。该变更不改变 HTTP 接口和 Extension 数据格式，不要求提升 `spec.requires`。

### 索引支持语义版本和启动快照

从 Halo 2.28.0 开始，使用 `IndexSpecs.single()` 或 `IndexSpecs.multi()` 声明的索引支持 `.version(int)`，默认版本为 `1`。当索引函数的取值语义发生变化时，插件必须递增该版本，否则 Halo 可能复用旧的启动快照，返回与数据库不一致的查询结果。

Halo 与插件在重启、启停或升级时可以从索引快照恢复 Extension 索引，减少大型数据集下的启动耗时。快照保存在工作目录的 `indices/snapshots` 下，缺失、损坏或不兼容时自动全量重建，无需手动维护。该能力不改变现有的索引声明方式，也不要求提升插件或主题的 `spec.requires`；自定义索引构建器需要按上述规则处理版本。详细说明请参考[自定义模型 > 索引版本与启动快照](./api-reference/server/extension.md#index-version-and-snapshots)。

### 新增通用筛选栏与列表工具栏组件

从 Halo 2.28.0 开始，`@halo-dev/components` 新增 `VFilterBar`、`VFilterBarItem`、`useFilterBarEntry` 和 `VListToolbar`：`VFilterBar` 组合多个筛选控件，在任意筛选有值时提供一键清除，宽度不足时收纳为统一筛选面板；`VFilterBarItem` 和 `useFilterBarEntry` 用于把自定义控件接入筛选栏；`VListToolbar` 把列表的全选、搜索、批量操作、筛选和刷新放在同一行，并根据可用宽度调整布局。

同一版本新增的 `VFilterDropdown` 和 `VFilterDateRangeDropdown` 放进 `VFilterBar` 后自动注册为筛选项，使用紧凑触发器，未选择时只显示标签、选择后以胶囊样式显示当前值，并新增 `deselectable`、`ariaLabel` 属性，`variant` 新增 `plain`。之前 2.28.0 预发布期间提供的 `VFilterDropdownGroup` 已被 `VFilterBar` 取代，类型 `FilterDropdownGroupSpacing` 随之更名为 `FilterBarSpacing`；`VFilterDropdown` 未选择时也不再显示清除选项的文字。原先在 Console 中全局注册的 `FilterDropdown` 和 `FilterCleanButton` 仍然保留，已有插件无需修改；新插件建议使用新组件。详细文档请参考[筛选栏](./api-reference/ui/base-components/filter-bar.md)、[筛选下拉](./api-reference/ui/base-components/filter-dropdown.md)和[列表工具栏](./api-reference/ui/base-components/list-toolbar.md)。

### 新增日期选择组件

从 Halo 2.28.0 开始，`@halo-dev/components` 新增日期、日期时间和日期范围选择组件：`VDatePickerPanel`、`VDateTimePickerPanel`、`VDateRangePickerPanel`、`VDateTimeRangePickerPanel`，以及在面板外提供触发器的 `VDatePickerDropdown`、`VDateRangePickerDropdown` 和筛选栏变体 `VFilterDateRangeDropdown`。所有值都是普通字符串（`YYYY-MM-DD`、`YYYY-MM-DDTHH:mm` 或 `{ start?, end? }`），调用方不需要依赖 `@internationalized/date`。

Console 和用户中心的发布时间、个人访问令牌过期时间等输入框已改用这些组件，修复了 Firefox 无法选择时间的问题。表单 Schema 中也可以使用新增的 `datepicker` 和 `datetimepicker` 输入类型，详细说明请参考[日期选择](./api-reference/ui/base-components/date-picker.md)和[表单定义 > datepicker](../form-schema.md#datepicker)。

### 日期选择与筛选栏支持禁用和只读状态

从 Halo 2.28.0 开始，`VDatePickerDropdown`、`VDateRangePickerDropdown` 和 `VFilterDateRangeDropdown` 新增 `readonly` 属性，表单 Schema 的 `datepicker` 和 `datetimepicker` 输入类型也支持 `readonly`。禁用时日期时间选择器不能打开或修改值；只读时可以打开面板浏览和切换月份，但预设、日历、时间、底部清除与确认按钮以及筛选栏的共享清除都不会修改值。`VFilterBar` 新增 `clearDisabled` 暴露属性，`clear` 插槽新增同名参数，`FilterBarEntry` 新增可选的 `isDisabled` 和 `getCanClear` 回调；当有值的筛选都不可清除时，共享清除按钮会禁用。详细说明请参考[日期选择](./api-reference/ui/base-components/date-picker.md)和[筛选栏](./api-reference/ui/base-components/filter-bar.md)。

### 筛选栏支持统计外部筛选数量并完善统一面板

从 Halo 2.28.0 开始，`VFilterBar` 新增 `externalFilterCount` 属性，用于声明筛选栏之外生效的筛选条件数量。传入的值会和筛选栏内的筛选项一起计入 `activeCount`、窄屏统一触发按钮的角标和无障碍名称；未设置时，`hasExternalFilters` 为 `true` 仍计为 1 个已启用筛选，已有用法不需要修改。没有任何可显示在统一面板中的筛选项时，窄屏下不再显示统一筛选图标按钮，避免打开空的「无结果」面板；清除按钮仍按筛选状态显示。禁用的筛选项在统一面板中不可选择或展开，`VFilterDropdown` 和 `VFilterDateRangeDropdown` 的 `disabled` 状态会同步到统一面板；行内触发器的无障碍名称改为按当前界面语言拼接标点和操作提示。详细说明请参考[筛选栏](./api-reference/ui/base-components/filter-bar.md)和[筛选下拉](./api-reference/ui/base-components/filter-dropdown.md)。

### 新增通用表格组件

从 Halo 2.28.0 开始，`@halo-dev/components` 新增 `VTable` 和 `createTableColumnHelper`，用于展示多列数据，支持列定义、列级排序、行选择、展开行、多级表头、固定列、列宽调整和虚拟滚动。组件基于 TanStack Table 构建，依赖已打包进组件库，插件不需要额外安装。原先的 `VEntity` 系列组件保持不变，卡片式单列列表仍可使用；需要横向对比多个字段时可以使用新组件。详细文档请参考[表格](./api-reference/ui/base-components/table.md)。

### 新增浮层组件

从 Halo 2.28.0 开始，`@halo-dev/components` 新增 `VPopover`，用于在触发元素旁展开包含表单、输入框或提示内容的浮动面板。它支持 `v-model:open` 受控打开状态、12 种弹出位置、箭头、与触发器等宽以及自定义面板样式。

组件基于 Reka UI 构建，提供碰撞检测、按 Esc 或点击外部关闭、关闭后焦点回到触发器，以及配套的无障碍属性。原有的 `VDropdown` 仍用于操作菜单，2.28.0 起改为基于 Reka UI 实现，详见[下拉菜单](./api-reference/ui/base-components/dropdown.md)。此外还提供 `closeOnFocusOutside`、`closeOnTriggerDetached` 属性和 `open-auto-focus`、`close-auto-focus` 事件，用于在面板中连续操作、接管焦点交接以及处理触发器被移除的情况。详细文档请参考[浮层](./api-reference/ui/base-components/popover.md)。

### 下拉菜单改为 Reka UI 实现并支持键盘导航

从 Halo 2.28.0 开始，`@halo-dev/components` 的 `VDropdown` 不再重新导出 floating-vue 的 `Dropdown`，改为基于 Reka UI 的 DropdownMenu 实现。导出的 `VDropdown`、`VDropdownItem`、`VDropdownDivider`、`vClosePopper` 指令和 `VDropdownPlacement` 类型保持不变。

菜单现在提供菜单语义和完整键盘操作：`↓`、`↑` 移动，`Home`、`End` 跳到首尾，`Enter` 或空格执行，`Esc` 关闭并把焦点还给触发元素，禁用项会被跳过。`VDropdownItem` 新增 `checkable` 属性，用于一组互斥选项（渲染为单选菜单项并输出 `aria-checked`）；`VDropdown` 新增 `arrow`、`autoHide`、`popperClass`、`unmountOnHide` 属性，并支持在菜单项中嵌套子菜单。

行为变化：`triggers` 默认值由 `hover`、`focus` 改为 `["click"]`，`distance` 默认值由 0 改为 5；floating-vue 特有的 `theme`、`disabled` 属性和 `triggers` 的 `hover`、`focus` 取值不再生效，需要禁用时请直接控制触发元素。弹出层的 `.v-popper__popper`、`.v-popper__inner` class 仍然保留，针对下拉菜单的插件样式无需调整。详细文档请参考[下拉菜单](./api-reference/ui/base-components/dropdown.md)。

### 文字提示改为 Reka UI 实现

从 Halo 2.28.0 开始，`@halo-dev/components` 的 `VTooltipComponent` 和 `v-tooltip` 指令不再基于 floating-vue，改为基于 Reka UI 的 Tooltip 实现。组件和指令的导出、`#popper` 插槽、`show()`/`hide()` 方法、`shown` 受控状态以及 `update:shown`、`show`、`hide` 事件保持不变，已有用法无需修改。

行为变化：`distance` 默认值由 0 改为 5。`VTooltipComponent` 在悬停和聚焦时自动显示，`triggers` 支持 `hover`、`focus` 和空数组（只通过 `show()`/`hide()` 等编程方式控制）；传入 `click`、`pointer`、`touch` 时不生效并在开发环境输出警告，需要点击展开的浮层请改用 `VPopover`。`autoHide` 默认 `true`，点击提示外部时关闭，也可传 `false` 或接收原始指针事件的判断函数，按 Esc 始终关闭提示。`showTriggers`、`hideTriggers`、`popperTriggers`、`handleResize`、`instantMove`、`eagerMount`、`disposeTimeout` 仅为兼容旧代码保留，不再影响行为，传入时在开发环境输出废弃警告。`v-tooltip` 指令的 `triggers` 支持 `hover`、`focus`、`click`、`touch`、`pointer`，同一事件同时用于显示和隐藏时（例如 `triggers: ["click"]` 或 `dropdown` 主题）重复触发会在显示与隐藏之间切换；`content` 为数字 `0` 时也会正常显示，只有 `null`、`undefined`、`false` 和空字符串视为无内容。提示浮层只在打开时挂载，关闭后不再在 `document.body` 留下 teleport 锚点。详细文档请参考[文字提示](./api-reference/ui/base-components/tooltip.md)。

### 新增抽屉组件

从 Halo 2.28.0 开始，`@halo-dev/components` 新增 `VDrawer`，用于从屏幕边缘展开次级任务和上下文面板，适合在不离开当前列表或编辑页的情况下修改某一条内容的设置。它支持四个方向、像素或 CSS 长度的尺寸、模态与非模态模式、内嵌悬浮样式，以及底部抽屉的吸附点和拖拽关闭。

组件基于 Reka UI 的 Dialog 原语构建（Reka UI 没有独立的 Drawer 原语），提供遮罩点击、Esc、关闭按钮和异步 `beforeClose` 组成的关闭流程，焦点陷阱与关闭后的焦点还原由 Reka UI 负责。`VModal` 保持不变，居中的对话框仍使用它；已有用法无需修改。详细文档请参考[抽屉](./api-reference/ui/base-components/drawer.md)。

### 新增骨架屏组件

从 Halo 2.28.0 开始，`@halo-dev/components` 新增 `VSkeleton` 和 `VSkeletonText`，用于在数据加载时展示内容轮廓。`VSkeleton` 支持 `rect`、`text`、`circle` 三种形状，`shimmer`、`pulse`、`none` 三种动画，`width`、`height` 接受像素数字或 CSS 长度，可通过 `as` 指定根元素；默认样式使用零特异性选择器，普通 Tailwind 类即可覆盖尺寸和圆角。`VSkeletonText` 在其上组合出多行文字占位，支持行数、逐行宽度和行距。骨架块对辅助技术隐藏，并遵循系统的「减弱动态效果」设置。详细文档请参考[骨架屏](./api-reference/ui/base-components/skeleton.md)。

行为变化：`VPageHeader` 的加载骨架改用 `VSkeleton` 渲染，`--page-header-skeleton` 和 `--page-header-skeleton-highlight` 两个 CSS 变量随之移除，原先覆盖这两个变量的样式需要改为覆盖 `--v-skeleton-bg` 和 `--v-skeleton-highlight`；`loading` 的视觉效果与之前一致。

### 新增分段控件

从 Halo 2.28.0 开始，`@halo-dev/components` 新增 `VSegmentedControl`，用于在少量互斥选项之间切换视图、筛选条件或模式。选项支持文字、图标、图标加文字，并新增 `badge` 字段在选项旁显示数量或短标签，`size` 提供 `xs`、`sm`、`md` 三档，`orientation` 支持水平与垂直排列，`block` 让控件占满父容器，`disabled` 可禁用整个控件或单个选项。组件基于 Reka UI 的单选组构建，提供单选组语义、方向键切换、图标选项的 `ariaLabel` 无障碍名称与悬停提示；选中项使用滑动指示器，遵循系统的「减弱动态效果」设置。Halo 控制台的附件库视图切换、仪表盘设计器断点选择、预览弹窗的设备切换，以及用户中心的通知筛选已改用该组件。详细文档请参考[分段控件](./api-reference/ui/base-components/segmented-control.md)。

### 组件库内置文案跟随界面语言

从 Halo 2.28.0 开始，`@halo-dev/components` 的内置文案（分页、表格、确认框、抽屉、标签栏、筛选和日期选择等）跟随 Console 和用户中心的语言，不再固定为中文或英文。组件属性未显式传入文案时使用内置文案，传入时仍然优先。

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
