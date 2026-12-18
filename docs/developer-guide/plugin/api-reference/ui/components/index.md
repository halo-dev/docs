---
title: 业务组件
description: 直接调用 Halo Console 和用户中心全局注册的业务组件与指令来扩展管理界面功能
overview: true
---

除了[基础组件库](../base-components/index.md)，Halo 还封装了一些与具体业务相关的组件和指令。这些组件已经在 Console 中全局注册，其中除 `PluginDetailModal` 仅在 Console 提供外，其余组件在用户中心同样可用。你可以在插件中直接使用，无需额外安装或引入。

:::info 关于在线预览
以下业务组件依赖 Console 运行时（路由、权限、API 客户端等），无法在文档站中独立渲染，因此示例仅展示代码，不提供在线预览。将示例放入插件 UI 并在 Console 中加载后即可查看效果。
:::

以下是所有可用的业务组件和指令：
