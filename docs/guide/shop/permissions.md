---
title: 商城权限与角色
description: 为 Halo 商城配置细粒度角色与个人令牌权限，按订单、商品、虚拟交付、订阅、客户、营销、统计和设置等能力分配后台成员与外部系统权限。
---

:::note 适用范围
本页适用于 **Halo 商城版 2.28.0 及以上版本**，限 [Halo 商城版](../prepare.md#发行版本) 可用。
:::

商城模块使用 Halo 的 RBAC 体系，把后台操作拆分为按模块分组的原子权限模板。你可以把这些权限模板组合成自定义角色分配给后台成员，也可以在创建个人令牌（PAT）时只勾选外部系统需要的权限。

## 权限如何生效

- 控制台会按当前用户的权限显示或隐藏菜单、页面与操作按钮；没有某个模块的查看权限时，对应菜单不会出现，相关的关联查询也不会执行。
- 权限同时由服务端 API 校验：即使界面上看不到某个操作，直接调用接口也需要对应的权限。
- 个人令牌按创建时勾选的权限模板授予 API 范围，适合给外部系统或脚本使用最小权限。

## 内置角色：商城管理员

「商城管理员」（`ecommerce-manager`）是系统保留角色，聚合了除支付方式配置外的全部商城运营与管理权限，并包含附件管理和用户查看权限，适合负责日常店铺运营的成员。

- **分配角色**：进入 **用户 -> 用户管理**，在成员行的更多操作中选择分配角色，勾选 **商城管理员**。分配角色的一般操作见[用户与权限](../use/users.md#分配角色)。
- **自定义更小的角色**：进入 **用户 -> 角色管理** 新建角色，只勾选需要的权限模板，再分配给成员。权限选择器会按模块分组并显示权限说明，支持折叠分组、全选/半选和关键词搜索。
- **权限依赖**：勾选依赖其他权限的模板时，控制台会自动联动勾选关联的查看权限。例如勾选「导出订单数据」会自动勾选「订单查看」。

:::note 支付方式仍仅限超级管理员
支付方式配置（`payment-providers`、`payment-methods`、`sales-channels/payment-methods`）涉及支付网关配置密钥，目前保持仅超级管理员可访问，无法通过角色模板或个人令牌委派。非超级管理员的店铺设置和销售渠道弹窗中不会显示支付方式相关内容。
:::

## 权限模板分组

以下为商城权限模板的中文名称与说明，控制台权限选择器中展示的名称和描述与此一致。模板标识可在自定义角色或 API 权限配置中使用。

### 商城 · 订单

- **订单查看**（`role-template-ecommerce-orders-view`）：查看订单列表、详情、统计、履约记录、物流信息、支付流水、退款记录与操作时间线。
- **支付诊断**（`role-template-ecommerce-orders-payment-diagnostics`）：查看支付网关原始响应与回调内容，用于排查支付问题。包含订单查看。
- **代客创建订单**（`role-template-ecommerce-orders-create`）：在后台或通过 API 代替客户手动创建订单。包含订单查看。
- **添加订单备注**（`role-template-ecommerce-orders-note`）：在订单时间线中添加内部管理备注。包含订单查看。
- **订单发货与履约**（`role-template-ecommerce-orders-fulfill`）：发起订单发货、重发外部履约通知、上报发货结果、重试失败履约、查询承运商及刷新或手动添加物流轨迹。包含订单查看与订单发货上报。
- **处理退款申请**（`role-template-ecommerce-orders-refunds-manage`）：完成或拒绝客户提交的退款申请。包含订单查看。
- **订单发货上报**（`role-template-report-ecommerce-fulfillments`）：供外部履约系统查询订单并上报订阅订单行的发货完成状态。
- **标记订单已支付**（`role-template-ecommerce-orders-mark-paid`）：手动将待支付订单标记为已支付，涉及资金入账，请谨慎授权。包含订单查看。
- **取消订单**（`role-template-ecommerce-orders-cancel`）：取消未完成或待支付订单。包含订单查看。
- **删除订单**（`role-template-ecommerce-orders-delete`）：删除已取消或已归档的订单记录。包含订单查看。
- **导出订单数据**（`role-template-ecommerce-orders-export`）：获取导出选项并批量导出订单与客户明细数据。包含订单查看。

### 商城 · 商品

- **商品查看**（`role-template-ecommerce-products-view`）：查看商品、分类、标签、属性模板、订阅计划配置、运费模板与履约方式。
- **商品创建与编辑**（`role-template-ecommerce-products-edit`）：新建商品及编辑商品基础信息、详情、规格、标签、运费模板与关联商品，不含上下架和删除。包含商品查看。
- **商品上下架**（`role-template-ecommerce-products-publish`）：调整单个或批量商品的上架、下架状态。包含商品查看。
- **删除商品**（`role-template-ecommerce-products-delete`）：删除单个或批量商品。包含商品查看。
- **分类、标签与属性模板管理**（`role-template-ecommerce-product-taxonomy-manage`）：创建、编辑、排序和删除商品分类、商品标签与规格属性模板。包含商品查看。
- **订阅计划与规则管理**（`role-template-ecommerce-subscription-plans-manage`）：配置订阅档次与权益、计费计划、订阅策略及升降级变更规则。包含商品查看。

### 商城 · 虚拟交付

- **卡密（CDK）查看**（`role-template-ecommerce-cdks-view`）：查看虚拟商品的卡密库存与发放状态，包含卡密明文，请谨慎授权。
- **卡密（CDK）导入与管理**（`role-template-ecommerce-cdks-manage`）：批量导入与删除虚拟商品卡密，适合外部补货或发卡脚本使用。包含卡密查看。
- **数字资源管理**（`role-template-ecommerce-digital-resources-manage`）：查看、上传、编辑与删除虚拟商品的数字下载资源及鉴权配置。
- **虚拟交付配置管理**（`role-template-ecommerce-virtual-delivery-configs-manage`）：管理虚拟商品交付策略、远程发卡地址与鉴权 Token、可复用卡密交付预设，并执行远程连通测试。

### 商城 · 订阅

- **客户权益查询**（`role-template-ecommerce-entitlements-view`）：仅查询客户在指定商品下的当前有效订阅权益快照，是外部业务网关鉴权专用的最小权限。
- **订阅查看**（`role-template-ecommerce-subscriptions-view`）：查看客户订阅列表、详情、统计、有效权益与订阅变更流水。包含客户权益查询。
- **取消订阅**（`role-template-ecommerce-subscriptions-cancel`）：立即取消客户的活跃订阅。包含订阅查看。

### 商城 · 客户

- **客户查看**（`role-template-ecommerce-customers-view`）：查看客户列表、详情、统计信息与收货地址。
- **客户编辑**（`role-template-ecommerce-customers-edit`）：修改客户备注及启用或拉黑客户状态。包含客户查看。

### 商城 · 营销

- **折扣活动查看**（`role-template-ecommerce-discounts-view`）：查看商城折扣活动列表与规则详情。
- **折扣活动管理**（`role-template-ecommerce-discounts-manage`）：创建、编辑和删除商城折扣活动。包含折扣活动查看。
- **优惠券查看**（`role-template-ecommerce-coupons-view`）：查看优惠券列表、面额规则与发放状态。
- **优惠券管理**（`role-template-ecommerce-coupons-manage`）：创建、编辑和删除优惠券模板，不含向用户发放。包含优惠券查看。
- **优惠券发放**（`role-template-ecommerce-coupons-distribute`）：向指定客户手动或自动发放已有优惠券，不能修改券面额与规则。包含优惠券查看。

### 商城 · 数据统计

- **数据统计查看**（`role-template-ecommerce-statistics-view`）：查看商城每日订单销售额与单量统计数据。

### 商城 · 设置与集成

- **店铺基础设置管理**（`role-template-ecommerce-settings-shop-manage`）：查看与修改店铺基础信息、小程序登录配置、订单编号规则、物流跟踪与订单设置。
- **运费与履约方式管理**（`role-template-ecommerce-settings-shipping-manage`）：管理运费模板、履约方式及查看可用履约提供商。
- **销售渠道管理**（`role-template-ecommerce-settings-sales-channels-manage`）：创建、编辑和删除商城销售渠道，渠道支付方式绑定仅限超级管理员。
- **Webhook 查看**（`role-template-ecommerce-webhooks-view`）：查看商城 Webhook 配置、订阅事件类型与投递日志。
- **Webhook 负载查看**（`role-template-ecommerce-webhooks-payloads-view`）：查看 Webhook 投递日志中的原始请求与响应内容。包含 Webhook 查看。
- **Webhook 管理**（`role-template-manage-webhooks`）：创建、修改、删除 Webhook，发送测试事件与重新投递日志。包含 Webhook 查看与 Webhook 负载查看。

## 个人令牌与最小权限

为外部系统签发个人令牌时，建议按以下步骤限制权限范围：

1. 在控制台新建一个专用的 Halo 用户，只分配该对接需要的角色或权限模板，不要使用超级管理员账号。
2. 用该用户登录个人中心，在[个人令牌](../use/user-center.md#个人令牌)中创建令牌，只勾选需要的角色或权限模板。勾选有依赖关系的模板时，会自动联动勾选依赖项。
3. 令牌只在创建时完整显示一次，请妥善保存。外部系统调用接口时在请求头携带 `Authorization: Bearer pat_xxx`。

常见对接场景与推荐模板：

| 对接场景                                             | 推荐权限模板                                                                                                                              |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| 外部履约系统读取订单并上报订阅订单行发货             | 订单发货上报（`role-template-report-ecommerce-fulfillments`）                                                                             |
| 外部业务网关核验客户是否拥有某个商品的有效订阅权益   | 客户权益查询（`role-template-ecommerce-entitlements-view`）                                                                               |
| 外部补货或发卡脚本批量导入、删除卡密                 | 卡密（CDK）导入与管理（`role-template-ecommerce-cdks-manage`）                                                                            |
| 运营脚本查询客户订阅、权益与变更流水                 | 订阅查看（`role-template-ecommerce-subscriptions-view`）                                                                                  |
| 外部系统管理 Webhook 配置、发送测试事件并重投日志    | Webhook 管理（`role-template-manage-webhooks`）                                                                                           |
| 外部系统只需要读取订单并手动标记支付或取消未支付订单 | 标记订单已支付（`role-template-ecommerce-orders-mark-paid`）或取消订单（`role-template-ecommerce-orders-cancel`），两者均自动包含订单查看 |

订阅与履约对接的完整流程见[商城集成](../../developer-guide/shop/integration/overview.md)。
