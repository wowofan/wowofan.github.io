---
title: Payment Routing
tags: [payment, routing, cost-optimization]
---

# Payment Routing (支付路由)

Payment routing determines which payment channel or provider to use for a given transaction. Most merchants specify a fixed channel, but scenarios like bank card payments or WeChat online/offline integration require dynamic routing.

<div class="zh-trans">支付路由决定给定交易使用哪个支付渠道或服务商。大多数商户指定固定渠道，但银行卡支付或微信线上/线下封装等场景需要动态路由。</div>

## When Payment Routing Is Needed

- Bank card payments: choosing which third-party payment provider to use
- WeChat online/offline channel switching
- Multi-channel scenarios with no fixed destination

<div class="zh-trans">
- 银行卡支付：选择哪个第三方支付来完成支付
- 微信线上线下的封装切换
- 没有指定最终渠道的多渠道场景
</div>

## Routing Rule Configuration

### Fee-based Rules (费率规则)
- **Per-transaction fee (单笔费率)**: Fixed or percentage fee per transaction
- **Total volume fee (总额费率)**: Fee based on accumulated transaction volume
- **Tiered fee (阶梯费率)**: Fee structure that changes based on volume thresholds

<div class="zh-trans">
- **单笔费率**：每笔交易的固定或百分比费率
- **总额费率**：基于累计交易量的费率
- **阶梯费率**：基于交易量阈值变化的费率结构
</div>

### Marketing Rules (营销活动规则)
- Fixed-time per-transaction discount
- Per-transaction full reduction (满减)
- Per-transaction discount (折扣)
- Direct subsidy

<div class="zh-trans">
- 固定时间单笔优惠
- 单笔满减
- 单笔折扣
- 直接补贴
</div>

### Limit Rules (额度限制)
- Per-transaction limit
- Time-range total limit

<div class="zh-trans">
- 单笔额度限制
- 时间范围内总额度限制
</div>

### Service Metrics (服务指标)
- Failure rate (失败率)
- Average response time (平均响应时间)
- Exception rate (异常率)
- TPS (Transactions Per Second)

<div class="zh-trans">
- 失败率
- 平均响应时间
- 异常率
- TPS（每秒交易量）
</div>

### Special Configuration
- Fast settlement requirements
- Channel-specific capabilities

<div class="zh-trans">
- 快速结算要求
- 渠道特定能力
</div>

## Related Links

- [[payment-industry/concepts/payment-architecture|Payment Architecture (支付架构)]]
- [[payment-industry/concepts/payment-gateway|Payment Gateway (支付网关)]]
- [[payment-industry/concepts/payment-flow|Payment Flow (支付流程)]]
