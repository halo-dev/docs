---
title: 版本差异
description: Halo 商城主题开发相关的 Finder 返回结构、商品永久链接、订阅和游客交易流程版本说明。
---

本页记录与商城主题适配直接相关的变化。本系列代码示例以 **Halo 商城版 2.27** 为基线；完整接口模型见 [2.27 商城版 API](https://api.halo.run/?version=2.27-paid)。

## Halo 商城版 2.28.0

- 商城数据支持内容本地化：商品、分类、标签、订阅等级与计划、优惠券、折扣、支付方式、店铺设置和小程序首页设置接入 Halo 内容本地化。启用本地化插件后，`/shop/**` 页面与接口、电商用户中心和小程序接口、主题 Finder 和商城页面变量会按当前语言返回展示副本和本地化链接；用户中心接口支持 `language` 查询参数并回退到 `language` Cookie，小程序接口只识别 `language` 查询参数。商品详情页面向模板新增 `_resourceReference` 变量，值为当前商品稳定的 `Ref`。未启用本地化插件时行为不变。详见[内容语言](./storefront-api.md#内容语言)。
- 商品支持标签：商品响应新增 `tags`（`id`、`name`、`slug`），`/shop/products` 与 `productFinder.list` 新增 `tag` 筛选参数，`/shop/products` 页面新增 `tagOptions` 变量。
- 标签筛选在多个标签之间是“或”的关系，与其他筛选条件是“且”的关系。
- 新增主题端 `productTagFinder`，可通过 `productTagFinder.list({page, size})` 分页获取已发布商品的标签及对应商品数量。
- 商品支持相关商品：商品响应新增 `relatedProductIds`，商品详情页新增 `relatedProducts` 变量，按配置顺序返回已发布的相关商品；该变量在商品没有可展示的相关商品且开启同类目推荐时，返回同一分类下最新发布的 4 个商品。
- 新增控制台接口 `PUT /products/{id}/related-products`，请求体为 `productIds`（有序，最多 8 个）和 `bidirectional`（是否同步到对方商品），用于单独保存相关商品配置，不影响产品的其他字段。
- 商店设置新增 `relatedProductsFallbackEnabled`，默认开启，控制没有相关商品时是否展示同类目推荐。
- 商城新增物流服务和按地区运费。每个物流服务包含多个配送区域，区域通过 `billingType`（`FLAT` 统一运费、`BY_ITEM` 按件、`BY_WEIGHT` 按重量）定义一条计费规则。控制台启用 `GET /shipping-profiles`、`GET /shipping-profiles/{id}`、`POST /shipping-profiles`、`PUT /shipping-profiles/{id}`（返回 `204`）和 `DELETE /shipping-profiles/{id}`；请求使用 `isDefault` 和 `shippingZones`，区域项包含 `provinceCodes`、`billingType`、`firstUnit`、`firstPrice`、`additionalUnit`、`additionalPrice`（`provinceCodes` 为空表示兜底区域）；请求不再接收 `productVariantIds`，响应新增 `productCount`。
- 新增控制台接口 `PUT /products/{id}/shipping-profile`，请求体中的 `shippingProfileId` 为物流服务 ID，传 `null` 表示回退默认物流服务；`ProductResponse` 新增 `shippingProfileId`，`ProductVariantPayload` 移除 `shippingProfileId`。新增 `PUT /product-categories/{id}/shipping-profile`，对该分类及全部子分类下的实体商品批量设置 `shippingProfileId` 并返回 `affectedCount`，不会产生运行时继承。
- `CalculateResult` 新增 `shippingPending`，`shippingDetails` 改为按物流服务返回 `shippingProfileId`、`shippingProfileName`、`shippingZoneId`、`shippingZoneName` 和 `shippingFee`，按物流服务 ID 排序。新增 `POST /shop/checkout/{contextId}/shipping`，按 `selectedAddressId` 或 `provinceCode` 更新结算目的地并重算运费，返回 `CheckoutContextResponse`。
- `OrderResponse` 与 `AdminOrderResponse` 新增 `shippingDetails` 运费明细快照，订单条目的规格快照记录解析后的 `shippingProfileId`，订单导出字段新增 `SHIPPING_DETAILS`。`selectedShippingRateId` 保留兼容但已弃用并被忽略；用户中心 `PUT /apis/uc.api.ecommerce.halo.run/v1alpha1/checkout/{contextId}` 在保存后按新地址重算运费，改为返回 `200` 和 `CheckoutContextResponse`，不再返回 `204`。
- 商城新增实体订单物流追踪。订单详情页新增 `logistics` 和 `shipmentsByLabelId` 变量，用于展示运单物流状态、轨迹时间轴、降级提示和查询链接；`OrderResponse` 与 `AdminOrderResponse` 新增 `deliveredAt`，`FulfillmentLabelResponse` 新增 `id`、`carrierCode`、`trackingStatus`、`trackingEventAt`、`trackingProvider`、`trackingSyncedAt`、`shippedAt`、`deliveredAt`、`canceledAt`。用户中心新增 `GET /apis/uc.api.ecommerce.halo.run/v1alpha1/orders/{orderCode}/logistics`，Console 新增承运商列表、订单物流查询、运单刷新与手工补录接口；所有有效运单签收后会记录 `deliveredAt` 并提前自动确认收货时间。

- 新增订单设置 `OrderSetting`：控制台接口 `GET`/`PUT /ecommerceconfigs/order` 读写 `unpaidCancelMinutes`（1–10080，默认 1440）、`preShipmentRefundEnabled`（默认开启）和 `preShipmentRefundWindowDays`（1–365，默认 7）。新创建的订单（含控制台手动创建）按未支付自动取消时长设置 `expireAt`，到期后无法发起或确认支付，支付会话过期时间不超过订单过期时间，系统也会自动取消已过期的未支付订单。
- 新增发货前整单退款接口和模型。用户中心接口 `GET`/`POST /orders/{orderCode}/refunds`，控制台接口 `GET /orders/{id}/refunds`、`POST /orders/{id}/refunds/{refundId}/complete` 和 `POST /orders/{id}/refunds/{refundId}/reject`；用户中心与小程序角色模板新增权限资源 `orders/refunds`。确认退款会把订单更新为支付状态 `REFUNDED`、退款状态 `FULL` 并恢复库存；拒绝会把退款状态恢复为 `NONE`。订单时间线新增 `REFUND_REQUESTED`、`REFUND_COMPLETED`、`REFUND_REJECTED` 动作和 `REFUND` 分类。当前不调用支付网关退款，也不产生退款 Webhook 事件。
- `OrderResponse` 与 `AdminOrderResponse` 新增 `refundDeadlineAt` 和 `canRequestRefund`，`Order.RefundStatus` 新增 `REQUESTED`。退款申请仅支持已支付的打开订单、发货状态为待发货且全部为需配送的实体非订阅商品，并受退款开关、申请期限、退款状态和已有发货记录限制；存在待处理或已完成退款时会阻止发货，并按 `quantity - fulfilledQuantity - refundedQuantity` 限制可发货数量。
- 订单详情模板新增 `refunds` 退款记录变量，`canPay` 在订单超过支付截止时间后为 `false`，`canCancel` 仍按订单是否处于待支付或授权中且打开返回。

## Halo 商城版 2.27

- 新增基于 handle 的商品详情入口 `/shop/products/{handle}`，商品响应提供 `permalink`。旧数字 ID 入口 `/shop/product/{id}` 在商品有 handle 时重定向到永久链接。
- `productFinder` 新增 `getByHandle(handle)`。
- 新增订阅商品和 `subscriptionFinder`。`/shop/subscription/{handle}` 复用 `shop/product.html`，内置 `shop-buy-box` 根据商品类型展示订阅计划。
- 前台交易流程支持启用游客结算后的会话购物车、结算、订单访问和访问邮件找回。主题应使用匹配版本的组件与接口，处理游客邮箱、访问凭据和订单锁定状态。
- 订单详情由 `shop/order.html` 渲染，需处理 `locked`、`order`、`fulfillments`、`canPay`、`canCancel` 等变量。

从旧版模板升级时，重点复查商品链接、购买组件、结算请求地址、订单权限恢复和支付状态处理。复制到主题中的模板不会随 Halo 升级自动更新。

## Halo 商城版 2.23.2

`productFinder.list(params)` 的返回值从 2.23.0、2.23.1 中的 `Page<ProductResponse>` 改为 `ListResult<ProductResponse>`：

- 商品集合由 `content` 改为 `items`。
- 返回页码由 `number`（从 0 开始）改为 `page`（从 1 开始）。
- 总条数由 `totalElements` 改为 `total`。

`productCategoryFinder.list(params)` 仍返回 `Page`，不要对分类列表应用同样的字段替换。

## Halo 商城版 2.23

提供 `productFinder.list(params)` 和 `productCategoryFinder.list(params)`，用于在主题中分页查询商品与分类。

## 选择对应源码

从 [shop-templates 分支列表](https://github.com/lxware-dev/shop-templates/branches)选择与目标商城版本对应的 release 分支。`main` 为开发分支，可能包含暂未发布的功能。

主题采用源码二次开发时，模板、UI、客户端类型和后端需要作为一组验证。通用 Halo 主题能力的变化另见[主题 API 变更记录](../../theme/api-changelog.md)。
