---
title: Webhook
description: 配置 Halo 商城 Webhook，选择订单、支付、发货与订阅事件，查看投递记录并排查接收问题。
---

:::note 适用范围
本页适用于 Halo 商城版。Webhook 位于 **商店 -> 设置** 的 **集成** 分组；较早版本中它是侧边栏的独立 **Webhook** 菜单。可选事件以当前安装版本的创建表单为准。
:::

Webhook 会把订单、支付、发货和订阅事件以 HTTP `POST` 请求发送到外部系统，可用于对接 ERP、物流、营销或订阅服务。

本页介绍控制台配置和投递排查。开发接收服务时，参见[商城集成](../../developer-guide/shop/integration/overview.md)；订阅事件载荷与处理规则见[订阅 Webhook](../../developer-guide/shop/integration/subscription-webhook.md)。

## 创建 Webhook

登录 Halo 控制台，进入 **商店 -> 设置**，在 **集成** 分组中打开 **Webhook**，点击新建并填写：

- 名称：用于在控制台中辨认配置。
- URL：接收事件的 HTTPS 地址。
- 密钥：用于校验请求签名，应使用随机值并妥善保管。
- 事件：需要订阅的事件类型。
- 是否启用：停用后不会发送新的事件。

保存后，可以从列表发送测试事件。测试请求的事件类型是 `WEBHOOK_TEST`，测试订单号为 `TEST-ORDER`，金额为 `0`。

## 请求格式

请求正文是 JSON，基本结构如下：

```json
{
  "eventType": "ORDER_PAID",
  "timestamp": "2026-08-31T08:00:00Z",
  "webhookId": 1,
  "data": {}
}
```

常用请求头：

| 请求头                      | 说明                              |
| --------------------------- | --------------------------------- |
| `X-Halo-Event`              | 事件类型                          |
| `X-Halo-Signature-256`      | `sha256=<十六进制 HMAC>`          |
| `X-Halo-Delivery-Timestamp` | 本次投递时间                      |
| `X-Halo-Webhook-Id`         | 投递 ID；重试和手动重投时保持不变 |
| `X-Halo-Delivery-Attempt`   | 当前投递次数                      |

当前可能出现的业务事件包括：

- `ORDER_CREATED`
- `ORDER_PAID`
- `ORDER_CANCELLED`
- `PAYMENT_FAILED`
- `PAYMENT_CANCELLED`
- `FULFILLMENT_REQUESTED`
- `FULFILLMENT_SHIPPED`
- `FULFILLMENT_COMPLETED`
- `SUBSCRIPTION_*` 订阅事件

零元订单在创建时即视为已支付，会同时触发 `ORDER_CREATED` 和 `ORDER_PAID`。当前没有退款事件。订阅事件的含义、载荷与处理方式见[订阅 Webhook](../../developer-guide/shop/integration/subscription-webhook.md)。

当订单中还有未履约的订阅行或采用 Webhook 外部发卡模式的虚拟商品行时，支付后会发送 `FULFILLMENT_REQUESTED` 请求接入方交付；接入方完成交付后需要调用[履约回调](../../developer-guide/shop/integration/fulfillment-callback.md)上报。虚拟商品行的规格快照会附带 `virtualDeliveryType`、`virtualDeliveryMessage` 和 `virtualNotifyCustomer` 字段。

## 验证签名

使用 Webhook 密钥，对未经解析的原始请求正文计算 HMAC-SHA256，并使用常量时间比较校验签名：

```python
import hashlib
import hmac

expected = "sha256=" + hmac.new(
    secret.encode(), raw_body, hashlib.sha256
).hexdigest()

if not hmac.compare_digest(received_signature, expected):
    raise ValueError("invalid webhook signature")
```

不要先解析再重新序列化 JSON，否则字节变化会导致验签失败。

## 返回状态与重试

- `2xx`：投递成功。
- `4xx`：接收端拒绝请求，不再自动重试。
- `5xx` 或网络错误：按约 1 分钟、5 分钟、30 分钟、2 小时、8 小时的间隔重试，共最多投递 6 次。

Halo 等待接收端响应的超时时间为 10 秒。接收端应先完成验签和持久化，再尽快返回 `2xx`；耗时处理应放到后台任务。

## 防止重复处理

Webhook 采用至少一次投递，同一事件可能被重复发送。接收端应以 `X-Halo-Webhook-Id` 作为幂等键：已经处理过该 ID 时直接返回成功，不要重复扣库存、发货或记账。

不同订单中的事件通常按发布顺序发送，但失败重试可能造成交错，接收端仍需根据业务状态判断能否执行操作。

## 查看投递记录

在 Webhook 列表中打开投递记录，可以按状态和事件类型筛选记录，查看请求头、请求正文及响应结果。失败记录修复后，可以手动重新投递。

:::warning 数据与密钥安全
Webhook 数据可能包含订单金额、姓名、地址和手机号。请只使用 HTTPS，不要把密钥放入前端代码或日志，并限制投递记录和接收端日志的访问权限。
:::
