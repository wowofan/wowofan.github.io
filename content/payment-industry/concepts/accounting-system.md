---
title: Accounting System
tags: [payment, accounting, reconciliation, settlement]
---

# Accounting System (账务系统)

The accounting system handles financial record generation, internal reconciliation, channel statement processing, and error handling. It ensures data consistency between internal transaction records and external channel statements.

<div class="zh-trans">账务系统处理财务记录生成、内部对账、渠道账单处理和差错处理。它确保内部交易记录与外部渠道账单之间的数据一致性。</div>

## Core Functions

- **Account generation (账务生成)**: Create accounting entries from transaction events
- **Internal reconciliation (内部对账)**: Ensure accounting records match transaction records
- **Channel statement download (原始账单下载)**: Download statements from payment channels
- **Standard statement generation (生成标准账单)**: Normalize channel statements into unified format
- **Reconciliation (对账)**: Compare internal records with channel statements
- **Error handling (差错处理)**: Resolve discrepancies found during reconciliation

<div class="zh-trans">
- **账务生成**：根据交易事件创建账务条目
- **内部对账**：确保账务记录与交易记录匹配
- **原始账单下载**：从支付渠道下载账单
- **生成标准账单**：将渠道账单标准化为统一格式
- **对账**：将内部记录与渠道账单比对
- **差错处理**：解决对账过程中发现的差异
</div>

## Account Generation Process

1. Subscribe to transaction events (支付、退款、转账等)
2. Query accounting rules based on transaction event type
3. Generate accounting details according to rules
4. Persist accounting details to storage

<div class="zh-trans">
1. 订阅交易信息（支付、退款、转账等）
2. 根据交易事件查询生成账务的规则
3. 根据规则生成账务明细
4. 将账务明细落地存储
</div>

## Reconciliation Flow

### Internal Reconciliation
- Ensure each transaction record has matching accounting entries
- One transaction may generate multiple accounting entries

### Channel Statement Processing
- Download raw statements from channels
- Standardize statement fields (账单标准化)
- Persist standardized statements

### Bilateral Reconciliation (双向对账)
1. Use accounting system as base → compare against channel statement line by line
2. Matching data → mark as success; Mismatching data → mark as error
3. Reverse: Use channel statement as base → compare against accounting records
4. Matching data → mark as success; Mismatching data → mark as error

<div class="zh-trans">
### 双向对账
1. 以账务系统为准，逐笔比对渠道账单
2. 数据一致标记成功，不一致标记差错
3. 反向：以渠道账单为准，逐笔比对账务记录
4. 数据一致标记成功，不一致标记差错
</div>

## Error Types (差错类型)

- **Local loss (本地丢失)**: Channel statement data not found in accounting records
- **Channel loss (渠道丢失)**: Accounting data not found in channel statements
- **Data error (数据差错)**: Certain reconciliation fields don't match between accounting and channel

<div class="zh-trans">
- **本地丢失**：渠道账单的数据未在账务中查找到
- **渠道丢失**：账务中的数据未在渠道账单中查找到
- **数据差错**：账务与渠道某些对账字段未能对上
</div>

## Important Notes

- All errors must be verified by querying the channel for each order
- Some channels have inaccurate transaction success timestamps, especially in cross-day transactions
- If a same-day transaction has no statement, mark as error first and correct the next day

<div class="zh-trans">
- 针对差错都需向渠道查询每笔订单信息再次确认
- 有些渠道的交易成功时间有错误，一般出现在跨日交易中
- 当天交易无账单，先标记为差错，第二天再改正
</div>

## Retry Strategy for Statement Download

Use **incremental retry intervals** (递增时间重试) rather than fixed retry + timeout. Different banks have different statement availability times (e.g., some available after 8:00, others after 9:00). If retry fails after all attempts, escalate to manual processing.

<div class="zh-trans">账单下载应使用**递增时间重试**策略而非固定重试+超时。不同银行账单可查询时间不同（如有的8点后可查，有的9点后）。所有重试失败后标记人工处理。</div>

## Related Links

- [[payment-industry/concepts/fund-settlement-compliance|Fund Settlement Compliance (资金结算合规)]]
- [[payment-industry/concepts/mix-system|Mix System (Mix系统)]] — clearing command processing
- [[payment-industry/concepts/reconciliation-center|Reconciliation Center (对账中心)]]
- [[payment-industry/concepts/financial-reconciliation|Financial Reconciliation (财务对账)]]
- [[payment-industry/concepts/reconciliation-error-handling|Reconciliation Error Handling (差错处理)]]
- [[payment-industry/concepts/error-account-processing|Error Account Processing (差错账处理)]]
- [[payment-industry/concepts/clearing-system|Clearing System (清分系统)]]
- [[payment-industry/concepts/payment-architecture|Payment Architecture (支付架构)]]
- [[payment-industry/concepts/payment-flow|Payment Flow (支付流程)]]
- [[payment-industry/concepts/payment-risk-control|Payment Risk Control (支付风控)]]
- [[payment-industry/sources/financial-reconciliation-secrets|Source: Financial Reconciliation Deep Dive]]
- [[payment-industry/sources/error-account-processing-source|Source: Error Account Processing Procedures]]
