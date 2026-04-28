---
title: Clearing System
tags: [payment, clearing, settlement, reconciliation]
---

# Clearing System (清分系统)

The clearing system is a core module in payment institutions responsible for calculating transaction fees, computing costs, performing reconciliation, and generating settlement data. It sits between the online transaction system and the settlement system in the payment processing pipeline.

<div class="zh-trans">清分系统是支付机构的核心模块，负责计算交易手续费、核算成本、执行对账并生成结算数据。在支付处理流程中，它位于联机交易系统和结算系统之间。</div>

## Three-Module Payment Architecture

Payment institutions process transactions through three sequential system modules:

<div class="zh-trans">支付机构通过三个顺序系统模块处理交易：</div>

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Online    │───▶│  Clearing   │───▶│  Settlement │
│  System     │    │  System     │    │  System     │
│  (联机系统)  │    │  (清分系统)  │    │  (结算系统)  │
└─────────────┘    └─────────────┘    └─────────────┘
```

### 1. Online System (联机系统)
- Handles merchant transactions: payments, deductions, payouts, pre-authorizations
- Routes transactions to backend payment channels
- Records: transaction time, merchant, amount, type, debit channel

### 2. Clearing System (清分系统) ⭐
- Calculates merchant transaction fees by transaction type
- Computes transaction costs by debit channel
- Derives payment institution revenue (fees minus costs)
- Performs reconciliation: matches online transactions against channel flow files
- Generates error transactions for discrepancies
- Generates settlement flow files for matched transactions

### 3. Settlement System (结算系统)
- Consumes settlement flow files from clearing
- Generates merchant settlement data (outgoing payments)
- Generates incoming fund data from funding sources
- Produces payment institution revenue data
- Creates merchant statements for downstream reconciliation

<div class="zh-trans">
### 1. 联机系统
- 处理商户交易：支付、代扣、代付、预授权等
- 将交易路由到后端扣款渠道
- 记录：交易时间、商户、金额、类型、扣款渠道

### 2. 清分系统 ⭐
- 根据交易类型计算商户手续费
- 根据扣款渠道计算交易成本
- 手续费减去成本得出支付机构收益
- 执行对账：将联机交易信息与渠道流水文件核对
- 对差异流水生成差错交易
- 为匹配交易生成结算流水文件

### 3. 结算系统
- 消费清分系统生成的结算流水文件
- 生成商户结算数据（对外付款）
- 生成资金来款方数据
- 生成支付机构收益数据
- 为商户生成对账单
</div>

## Clearing & Reconciliation Flow

1. **Receive online transaction data** from the online system
2. **Receive channel flow files** from each funding source (debit channel)
3. **Calculate fees and costs** for each transaction
4. **Reconcile** online transactions against channel flow files
5. **Generate error transactions** for any discrepancies
6. **Hold settlement** for any channel with errors — ALL transactions for that channel are blocked
7. **Generate settlement flow files** only after all errors for a channel are resolved

<div class="zh-trans">
## 清分与对账流程

1. 从联机系统接收交易数据
2. 从各资金来源方（扣款渠道）接收流水文件
3. 计算每笔交易的手续费和成本
4. 将联机交易信息与渠道流水文件核对
5. 对差异生成差错交易
6. 有差错的渠道暂缓结算——该渠道所有交易都不生成结算流水
7. 差错全部处理后，才对该渠道所有交易生成结算流水文件
</div>

## Key Principle: All-or-Nothing Settlement

If any transaction in a channel batch has an error, the entire channel batch is held from settlement. This ensures complete data integrity before any funds are disbursed.

<div class="zh-trans">## 关键原则：整批结算

如果某渠道批次中有任何一笔交易存在差错，该渠道整批交易都不会生成结算流水文件。这确保了资金拨付前数据的完整性和一致性。</div>

## Related Links

- [[payment-industry/concepts/fund-settlement-compliance|Fund Settlement Compliance (资金结算合规)]]
- [[payment-industry/concepts/mix-system|Mix System (Mix系统)]] — clearing command processing
- [[payment-industry/concepts/reconciliation-center|Reconciliation Center (对账中心)]]
- [[payment-industry/concepts/financial-reconciliation|Financial Reconciliation (财务对账)]]
- [[payment-industry/concepts/reconciliation-error-handling|Reconciliation Error Handling (差错处理)]]
- [[payment-industry/concepts/accounting-system|Accounting System (账务系统)]]
- [[payment-industry/concepts/payment-gateway|Payment Gateway (支付网关)]]
- [[payment-industry/sources/financial-reconciliation-secrets|Source: Financial Reconciliation Deep Dive]]
