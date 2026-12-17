---
title: UI 主题（UITheme）
description: 从 Halo 2.28.0 开始，插件可以通过 UITheme 扩展资源为控制台和个人中心提供主题，并遵循语义变量与外观约束。
---

从 Halo 2.28.0 开始，控制台和个人中心的外观由 `UITheme` 扩展资源描述。它与站点主题 `Theme` 是两个不同的概念：`Theme` 决定访客看到的页面模板和样式，`UITheme` 只提供控制台和个人中心使用的语义设计变量。

插件可以通过 `UITheme` 为管理员和用户提供额外的控制台主题。主题会被注入到控制台和个人中心的页面中，用户在允许时可以切换，管理员也可以把它设为默认主题，或在控制台主题管理页面中基于它创建覆盖。

## 提供主题资源

在插件的 `src/main/resources/extensions` 目录下创建任意名称的 YAML 文件，声明一个 `UITheme` 资源：

```yaml title="src/main/resources/extensions/uitheme-my-theme.yaml"
apiVersion: ui.halo.run/v1alpha1
kind: UITheme
metadata:
  name: my-console-theme
spec:
  displayName: My Console Theme
  author:
    name: Example
    website: https://example.com
  appearance: both
  userSelectable: true
  tokens:
    shared:
      --ui-radius: "8px"
    light:
      --ui-color-primary: "oklch(0.55 0.15 285)"
      --ui-color-primary-foreground: "oklch(1 0 0)"
    dark:
      --ui-color-primary: "oklch(0.78 0.12 290)"
      --ui-color-primary-foreground: "oklch(0.21 0.03 285)"
```

插件启动后，Halo 会按 `apiVersion`、`kind` 和 `metadata.name` 创建或更新该资源。`metadata.name` 是主题的唯一标识，建议加上插件名前缀，避免和其他插件或内置主题冲突。标识只能使用小写字母、数字、连字符和点。

Halo 会自动为插件加载的资源添加 `plugin.halo.run/plugin-name` 标签，控制台主题列表据此把来源显示为「插件：插件名」。不要自行添加内置主题使用的 `ui.halo.run/builtin` 标签。

## 字段说明

| 字段                                      | 必填 | 说明                                                                                       |
| ----------------------------------------- | ---- | ------------------------------------------------------------------------------------------ |
| `spec.displayName`                        | 是   | 主题显示名称，不能为空，最多 100 个字符                                                    |
| `spec.author.name`、`spec.author.website` | 否   | 主题作者信息                                                                               |
| `spec.appearance`                         | 否   | 主题支持的外观：`light`、`dark` 或 `both`，默认 `both`                                     |
| `spec.userSelectable`                     | 否   | 用户是否可以在主题选择器中选择该主题，默认 `true`。设为 `false` 时只有管理员可以配置和使用 |
| `spec.formatVersion`                      | 否   | 主题变量结构版本，目前为 `1`，保持默认即可                                                 |
| `spec.tokens.shared`                      | 否   | 同时应用于浅色和深色外观的变量                                                             |
| `spec.tokens.light`                       | 否   | 只应用于浅色外观的变量，覆盖共享变量                                                       |
| `spec.tokens.dark`                        | 否   | 只应用于深色外观的变量，覆盖共享变量                                                       |

`appearance` 为 `light` 时不能包含 `tokens.dark`，为 `dark` 时不能包含 `tokens.light`。只支持一种外观的主题只会出现在对应的主题选择器中，不会被提供给另一种外观。

## 变量规则

`UITheme` 只接受语义设计变量，变量名必须以 `--ui-` 开头，并且只能包含字母、数字和连字符。变量值必须是非空字符串，长度不超过 1024 个字符，不能包含 `url()`、`image-set()`、`src()`、`expression()`、`@import`、分号、花括号、尖括号或反斜杠。不符合规则的主题会被拒绝保存。

主题变量来自 `@halo-dev/design-tokens` 的变量目录。常用的变量包括：

| 变量                                                                               | 说明                                                 |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `--ui-radius`                                                                      | 基础圆角，圆角梯度会按它重新计算                     |
| `--ui-font-sans`、`--ui-font-mono`                                                 | 界面使用的无衬线和等宽字体                           |
| `--ui-color-background`、`--ui-color-surface`                                      | 页面背景和面板背景                                   |
| `--ui-color-foreground` 及 `-secondary`、`-muted`、`-subtle`                       | 不同层级的文字颜色                                   |
| `--ui-color-border`、`--ui-color-input`、`--ui-color-ring`                         | 边框、输入框和焦点环                                 |
| `--ui-color-primary`、`--ui-color-primary-foreground`                              | 品牌主色及其前景色                                   |
| `--ui-color-danger`、`--ui-color-success`、`--ui-color-warning`、`--ui-color-info` | 状态色，每个状态色都需要同时提供对应的 `-foreground` |
| `--ui-opacity-disabled`                                                            | 禁用控件的统一不透明度，默认 `0.5`                   |

修改状态色时，需要同时设置它的 `-foreground`，否则文字或图标可能无法在背景上保持可读。主题可以覆盖圆角、字体、阴影等非颜色变量，但不应覆盖结构性变量，例如页面内边距。

悬停、选中和按下这三类表面状态由高级变量 `--ui-color-mix` 按 6%、8%、10% 的透明度派生，浅色外观默认叠加黑色、深色外观叠加白色。它们不在主题变量目录中，主题只需要通过 `--ui-color-mix` 统一调整交互强度，不必单独声明 `--ui-color-surface-hover`、`--ui-color-surface-selected` 或 `--ui-color-surface-pressed`。

## 管理员配置与覆盖

管理员可以在控制台的 **设置** → **主题** 中，为控制台和个人中心分别选择默认外观、浅色主题和深色主题，并决定是否允许用户切换外观和主题。设置保存在系统配置的 `uiTheme` 分组中。

管理员自定义内置主题或插件主题时，改动会保存为独立的 `UIThemeOverride` 资源，而不是修改原始主题。覆盖资源的 `metadata.name` 与基础主题相同，只保存与原始值不同的变量，因此升级 Halo 或插件不会清空管理员的调整。插件不需要自己创建覆盖资源。

主题在用户端是否可见由两个条件决定：`spec.userSelectable` 不能为 `false`，并且主题必须支持当前外观。管理员调整设置后，用户如果之前选择过不再可用的主题，会自动回退到兼容的默认主题。

## 运行时行为

Halo 会根据管理员配置为每个界面提供站点级的默认主题与变量，并在应用脚本加载前把默认变量注入 `console.html` 和 `uc.html`，避免页面先显示错误配色再切换。启动数据中的 `UIThemeBootstrap` 不再返回用户偏好，而是通过 `themeVersions` 提供每个可选主题支持的外观与内容指纹。

用户的外观和主题偏好保存在浏览器的 `localStorage`（键名 `halo:ui-theme`）中，不写入账号；同一浏览器中的控制台和个人中心共用这份选择，并通过 `storage` 事件在多个标签页之间同步。浏览器会根据 `themeVersions` 校验本地缓存和主题选择：主题内容更新后缓存的变量会失效并重新加载，已不可用的主题会回退到管理员配置的兼容默认主题。管理员关闭某个界面的外观或主题切换时，该界面会忽略本地偏好并使用管理员配置，但不会删除本地记录。

管理员的默认设置按界面分别配置；用户偏好则在浏览器内统一适用于控制台和个人中心，不同浏览器或设备之间互不同步。

插件样式应继续只使用语义变量，不要假设当前主题的名称或某组具体取值。外观仍通过 `data-theme` 的 `light`、`dark` 取值暴露，`dark:` 变体可以继续使用；主题名称由管理员和用户选择，可能来自任意插件或自定义主题，针对某个主题名写样式会在切换主题后失效。

主题提供的变量属于宿主页面，插件不需要也不应该为控制台或个人中心重新声明这些变量。插件自身的样式入口仍然只导入 `@halo-dev/design-tokens/tailwind.css`，由宿主注入实际取值。
