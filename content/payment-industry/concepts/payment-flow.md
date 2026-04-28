---
title: Payment Flow
tags: [payment, flow, transaction]
---

# Payment Flow (支付流程)

Payment flow describes the complete transaction lifecycle from user initiation to final settlement. Understanding the standard flow is essential for designing robust payment systems.

<div class="zh-trans">支付流程描述了从用户发起支付到最终结算的完整交易生命周期。理解标准流程对于设计健壮的支付系统至关重要。</div>

## Standard Payment Flow

1. User selects payment channel and enters merchant client
2. Merchant client sends payment parameters to merchant server
3. Merchant server initiates payment request to channel (some channels like Alipay skip this)
4. Channel returns payment credential to merchant server
5. Merchant server returns payment credential to merchant client
6. User completes payment via channel's payment control
7. Channel notifies merchant via async callback

<div class="zh-trans">
1. 用户选择支付渠道，进入商户客户端
2. 商户客户端发送支付要素到商户服务端
3. 商户服务端发起支付请求到渠道侧（个别渠道如支付宝不需要此步骤）
4. 渠道返回支付凭证到商户服务端
5. 商户服务端返回支付凭证到商户客户端
6. 用户调用支付控件完成支付
7. 渠道采用异步通知方法通知商户
</div>

## Critical: Async Notification vs Sync

**Important:** Payment success should always be determined by the server-side async notification from the channel, not the client-side sync callback. Using the C-side sync result to judge payment success is unreliable and error-prone.

<div class="zh-trans">**重要：** 支付成功应当始终以渠道服务端异步通知为准，而非客户端同步回调。以C端同步通知结果判断支付是否成功是不严谨的，会出问题。</div>

## Common Issues with Direct Channel Integration

- Channel API documentation changes may not be notified timely
- Some businesses lack async notification support
- Same business behaves differently across channels
- Each channel has its own exception handling requirements

<div class="zh-trans">
- 接口文档升级、变更不能及时得到通知
- 有些业务没有异步通知
- 同一业务在不同渠道表现不一样
- 各种渠道的各自异常
</div>

## Related Links

- [[payment-industry/concepts/payment-architecture|Payment Architecture (支付架构)]]
- [[payment-industry/concepts/payment-gateway|Payment Gateway (支付网关)]]
- [[payment-industry/concepts/payment-routing|Payment Routing (支付路由)]]
- [[payment-industry/concepts/accounting-system|Accounting System (账务系统)]]
