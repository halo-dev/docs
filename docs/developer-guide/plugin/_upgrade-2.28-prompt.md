请把当前 Halo 插件升级并适配到 Halo 2.28.0。开始前先阅读以下文档：

- 插件 API 变更日志（重点看 2.28.0）：https://docs.halo.run/developer-guide/plugin/api-changelog.md
- 样式与设计变量：https://docs.halo.run/developer-guide/plugin/basics/ui/styles.md
- UI 构建：https://docs.halo.run/developer-guide/plugin/basics/ui/build.md

先检查仓库中的 `plugin.yaml`、`build.gradle`、`ui/` 或 `console/` 目录和现有构建配置，保留项目已有的包管理器、Gradle 结构与代码风格。不要手动修改 `pnpm-lock.yaml`、`api-client`、`api-docs`、`build/` 等生成文件，需要时只用 pnpm 或项目已有的生成、构建命令更新；如果此前使用 `pkg.pr.new` 预览包，确认 lockfile 中不再有残留。按下面阶段实施，每阶段完成后运行对应验证，最后汇总改动与未验证项。

## 1. 版本与构建目标

- `plugin.yaml` 的 `spec.requires` 改为 `">=2.28.0"`，不要写预发布版本，Halo 的 SemVer 表达式不接受 prerelease。
- `build.gradle` 中的 Halo BOM（`run.halo.tools.platform:plugin`）和 `halo.version` 对齐 `2.28.0`；使用发布镜像时 `imageName` 用 `halohub/halo`，不要用只提供 `main`/`sha` 标签的 `halohub/halo-dev`。
- 将 `@halo-dev/components`、`@halo-dev/design-tokens`、`@halo-dev/api-client`、`@halo-dev/ui-shared`、`@halo-dev/ui-plugin-bundler-kit` 以及其他在用的 `@halo-dev/*` UI 包升级到 `2.28.0`。bundler-kit 从 `/vite` 或 `/rsbuild` 专用入口导入，包根入口已移除。
- 确认 UI 输出为 ESM：旧 IIFE 产物在 Halo 2.28 可能出现 `require is not defined`，导致路由、菜单和扩展不注册。`spec.requires` 为 `">=2.28.0"` 时可自动推导；无法推导时在 `viteConfig`/`rsbuildConfig` 显式设置 `format: "esm"` 和 `targetHaloVersion: "2.28.0"`。构建后检查最终 `ui-plugin.json` 的 `format` 为 `"esm"`，且产物中没有残留的 `require(`。
- 对照 API 变更日志检查服务端破坏性变更（如 openapi4j 依赖移除、搜索索引版本、本地化 API 等），按需调整后端代码。

## 2. CSS 分层隔离

- Halo 2.28 宿主在 `<head>` 第一个样式块声明 `@layer properties, theme, base, halo-plugins, components, utilities`。插件样式只能输出到 `halo-plugins.<pluginId>.*`（`<pluginId>` 是 `plugin.yaml` 的 `metadata.name`），不要重复声明宿主全局层序，也不要用 `:root`、`html`、`body`、`*` 写改变宿主的全局规则；不要定义 `--ui-*`、`--spacing`、`--font-*`、`--default-*`、`--color-*`、`--text-*`、`--radius-*`、`--shadow-*` 等宿主主题变量（带插件前缀的变量和 UnoCSS 专用别名除外）。
- Tailwind CSS v4：入口使用 `@reference "tailwindcss";`，用 `@import "tailwindcss/utilities.css" layer(halo-plugins.<pluginId>.utilities);` 输出工具类，再 `@import "@halo-dev/design-tokens/tailwind.css";`，并按需用 `@source` 扫描源码。不要引入 `@halo-dev/design-tokens/tokens.css` 或 `base.css`，也不要直接 `@import "tailwindcss"`。
- UnoCSS：使用 `presetWind4` 与 `@halo-dev/design-tokens/unocss` 的 `presetHaloDesignTokens({ preset: "wind4" })`，关闭 `preflights.reset`，`dark` 变体绑定 `[data-theme="dark"]`，设置 `variablePrefix`，并通过 `outputToCssLayers` 把 `default` 和所有子层映射到 `halo-plugins.<pluginId>` / `halo-plugins.<pluginId>.*`。Wind4 和 design-tokens preset 的 preflight 默认会在插件 `theme` 层写入 `--spacing`、`--text-*` 等 UnoCSS 变量；若不接受覆盖宿主同名变量，同时关闭 `preflights.theme` 并清空 design-tokens preset 的 `preflights`，只在插件根容器内映射 UnoCSS 专用变量到宿主 token。
- 插件自己写的 CSS 和 Vue SFC 的 scoped / 非 scoped `<style>` 也包进 `@layer halo-plugins.<pluginId>`。`@property`、`@keyframes`、`@font-face` 的名称要带插件前缀（如 `--<pluginId>-*`、`<pluginId>-*`）。
- 注意层序：宿主的 `components` 层和 `utilities` 层会压过插件层。确实需要跨层覆盖时给工具类加 `!` 后缀（如 `md:mt-0!`），且只作用于插件自己的界面；能用组件自身 prop（如 `VSpace` 的 `wrap`）就不要用工具类对抗宿主组件。原生 `input` 的边框或背景被宿主重置时，改由外层容器承载边框、背景、圆角和 `focus-within` 状态。
- 构建后审计所有 CSS：`@layer` 名称只允许 `halo-plugins.<pluginId>.*`，层外没有规则块，没有改变宿主的 `:root`/`html`/`body`/`*` 规则和宿主变量定义（带插件前缀的变量、UnoCSS 专用别名除外），全局 at-rule 均带插件前缀，`@import` 在最前面且带 `layer()`。

## 3. Design tokens

- 颜色、圆角、控件尺寸和交互状态统一使用 `@halo-dev/design-tokens` 的语义工具类或 `--ui-*` 变量，例如 `bg-surface`、`text-foreground`、`text-foreground-muted`、`border-border`、`rounded-base`、`h-control-md`、`px-control-x-md`、`text-control-md`；不要写死十六进制、`gray`/`slate` 等调色板或与控件尺寸相关的像素值。
- `2.28.0` 移除了开发期的 legacy 色板（`gray`/`slate`/`red`/`rose` 等）和 `secondary` 语义色，`surface-hover-subtle`、`surface-hover-strong`、`surface-pressed-strong` 也已移除。悬停、选中、按下分别使用 `bg-surface-hover`、`bg-surface-selected`、`bg-surface-pressed`，非交互填充使用 `bg-surface-fill`。
- 存量旧色板类可按语义映射（`white`→surface，`gray`/`slate`→surface/border/foreground，`red`/`rose`→danger，`green`/`emerald`→success，`orange`/`amber`/`yellow`→warning，`sky`/`cyan`→info，`teal`/`blue`→primary），但优先直接改成语义类；颜色会随宿主外观和主题自动切换。
- 插件自己的变量加插件前缀，只在自身容器内局部覆盖语义变量，不要在 `:root` 上覆盖宿主 `--ui-*` 变量；不要依赖具体主题名，跟随 `data-theme` 即可。
- 第三方组件（Monaco、GrapesJS、右键菜单、代码高亮等）将其 CSS 变量或主题映射到 `--ui-*`；只接受具体颜色的库需要解析 CSS 变量并监听 `data-theme` 切换。

## 4. 组件迁移

- 对照 2.28.0 变更日志迁移废弃 props：`VButton` 的 `type`/`ghost`/`circle` 改为 `color`/`variant`/`shape`（如 `type="secondary"` → `color="neutral" variant="solid"`），纯图标按钮补 `label`；`VTag` 的 `theme` 改为 `color`，`styles` 改为 `style` 或 `customColor`，默认尺寸改为 `md`，依赖点击的标签显式设置 `clickable`；`VAlert` 的 `type` 改为 `color`（默认改为柔和底色）；状态点 `state` 改为 `color`，`processing` 已移除；`VTabs`/`VTabbar` 的 `type` 改为 `variant`。
- 弹层组件采用严格受控：`VModal`、`VDialog`、`VDrawer`、`VPopover`、`VDropdown`、`VTooltipComponent` 只要传入 `visible`/`open`/`shown`（包括显式 `false`），关闭和状态变更只发出 `update:*`，不再自行修改状态。只传了受控属性但没有监听 `update:*` 的调用点必须改为 `v-model:*` 或监听 `update:*`（不要只监听 `@close`）；全局扫描所有弹层调用点。
- `VDropdown` 和 `VTooltip` 改为 Reka UI 实现：`VDropdown` 的 `triggers` 默认改为 `["click"]`、`distance` 默认改为 `5`，floating-vue 的 `theme`/`disabled` 与 `hover`/`focus` 触发不再生效；`VTooltip` 不再支持 `click`/`pointer`/`touch` 触发，需要点击展开的浮层改用 `VPopover`。
- 自研控件优先替换为 Halo 内置组件：`VPageShell` + `VPageHeader`（顶层页面把 `VPageHeader` 放进 `#header`，页面不再手写外壳 padding）、`VTable`/`createTableColumnHelper`、`VDrawer`、`VPopover`、`VBadge`、`VSkeleton`、`VSegmentedControl`、`VFilterBar`/`VFilterDropdown`/`VDateRangePickerDropdown`、`VListToolbar`、`VActionBar` 等。没有等价内置组件的第三方库可以保留并说明原因。
- 注意内置组件布局细节：`VCard` 的 1px 边框来自 `box-shadow` ring，紧贴无 padding 的 `overflow` 容器会被裁切（给卡片列加 `p-px`），header slot 内不要放铺满宽度的不透明背景否则会盖住圆角；`VSegmentedControl` 在窄屏注意外层横向滚动；`VTable` 的列隐藏断点不会自动沿用旧表，迁移时显式保留。
- `VModal` 的 `actions` 插槽不再为裸 `<span>` 提供样式，操作按钮改用 `VButton`；`AnnotationsForm` 的 `handleSubmit()` 已改为异步；`VPageHeader` 根元素改为 `<header>`、标题改为 `h1` 且默认显示底部分隔线；表单 Schema 的 `datepicker`/`datetimepicker`、`array` 的 `itemFormMode` 等按对应文档调整。

## 5. 验证与汇报

- 运行项目现有的类型检查、Lint、单元测试、前端构建和 Gradle 构建，不要通过删改测试来掩盖问题。
- 构建产物审计：所有 `@layer` 位于 `halo-plugins.<pluginId>.*`，无未分层规则、无改变宿主的 `:root`/`html`/`body`/`*` 规则、无宿主变量定义（带插件前缀的变量、UnoCSS 专用别名除外）、无未加前缀的 `@property`/`@keyframes`/`@font-face`；`ui-plugin.json` 的 `format` 为 `esm`。
- 在真实 Halo 2.28.0 实例上安装并启用打包后的 JAR（不要只依赖单测或开发服务），确认插件状态为 `STARTED`。用真实浏览器检查关键页面在浅色/深色、桌面与 390px 窄屏下的表现：无横向溢出、无控制台错误、弹层和下拉可正常开关、组件交互正常；通过控制台用户菜单切换外观；如实例支持切换 UITheme（如 Catppuccin），确认插件样式跟随宿主 token 变化。
- 最后汇总修改的文件与各阶段改动、迁移的组件和 token、执行的检查命令及结果、真实浏览器验证覆盖范围；无法验证的部分明确标注。
