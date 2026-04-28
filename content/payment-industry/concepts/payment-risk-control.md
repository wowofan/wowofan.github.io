---
title: Payment Risk Control
tags: [payment, risk-control, security, compliance]
---

# Payment Risk Control (支付风控)

Payment risk control is a comprehensive system that identifies, evaluates, and mitigates risks across the entire payment lifecycle. The key approach is to clearly identify business risks, analyze root causes, and establish risk prevention rules.

<div class="zh-trans">支付风控是一个综合系统，在整个支付生命周期中识别、评估和缓解风险。核心方法是梳理清楚业务风险，分析风险原因，制定风险防范规则。</div>

## Data Sources

### Internal Data
- User/Merchant information (用/商户信息)
- Transaction data (交易数据)
- Account data (账户数据)
- Blacklist (黑名单)
- Device & location information (设备、位置信息)
- Log data (日志数据)

<div class="zh-trans">
### 内部数据
- 用（商）户信息
- 交易数据
- 账户数据
- 黑名单
- 设备、位置信息
- 日志数据
</div>

### External Data
- Third-party data purchases
- PBOC credit reporting (央行征信)
- Zhima Credit (芝麻信用)
- Partner data

<div class="zh-trans">
### 外部数据
- 第三方购买
- 央行征信
- 芝麻信用
- 合作数据
</div>

## Risk Control Process

### Pre-transaction (事前)
- Merchant onboarding review (入网审核)
- Risk assessment (风险评估)
- Per-transaction limit setting (单笔限额)
- Daily limit setting (单日限额)
- Frequency limit setting (频次设置)

<div class="zh-trans">
### 事前控制
- 入网审核
- 风险评估
- 单笔限额设置
- 单日限额设置
- 频次设置
</div>

### In-transaction (事中)
- Real-time analysis (实时分析)
- Multi-dimensional judgment (多维度判断)
- Direct rejection (拒绝)
- Interception with further verification or manual intervention (拦截)
- Delayed operation, e.g., large withdrawal requires time-period review (延迟操作)

<div class="zh-trans">
### 事中控制
- 实时分析
- 多维度判断
- 拒绝
- 拦截——进一步验证、人工介入
- 延迟操作（如用户大额提现，需时间段进行复核）
</div>

### Post-transaction (事后)
- Data analysis (数据分析)
- Patrol & warning (巡查、警告)
- Rating downgrade (降低评级)
- Upgrade prevention measures (升级防范措施)
- Logic refinement (逻辑完善)
- Feed back to pre/in-transaction rules (反馈至事前、事中规则中)

<div class="zh-trans">
### 事后控制
- 数据分析
- 巡查、警告
- 降低评级
- 升级防范措施
- 逻辑完善
- 反馈至事前、事中规则中
</div>

## Related Links

- [[payment-industry/concepts/payment-security|Payment Security (支付安全)]]
- [[payment-industry/concepts/payment-architecture|Payment Architecture (支付架构)]]
- [[payment-industry/concepts/accounting-system|Accounting System (账务系统)]]
