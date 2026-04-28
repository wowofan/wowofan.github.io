---
title: Reconciliation Error Handling
tags: [payment, reconciliation, error-handling, discrepancy]
---

# Reconciliation Error Handling (对账差错处理)

Reconciliation error handling is the process of identifying, categorizing, and resolving discrepancies found during financial reconciliation. Errors arise when internal transaction records do not match external channel statements.

<div class="zh-trans">对账差错处理是识别、分类和解决财务对账过程中发现的差异的过程。当内部交易记录与外部渠道对账单不匹配时，就会产生差错。</div>

## Three Classic Error Types

### 1. Long Payment (长款) — Received Too Much

**Definition**: The payment institution received more money than expected.

<div class="zh-trans">### 1. 长款——收的钱多了</div>

**Symptoms**:
- Channel statement shows a successful transaction
- Internal system shows the transaction as unpaid, timed out, or failed
- The merchant did not receive the transaction success notification

<div class="zh-trans">
**表现**：
- 渠道对账单有记录
- 内部系统交易状态为未支付、超时等
- 商户未收到交易成功信息
</div>

**Resolution**: Refund the transaction amount back to the user through the originating channel.

<div class="zh-trans">**处理方式**：通过来款渠道将交易资金返还用户。</div>

---

### 2. Short Payment (短款) — Received Too Little

**Definition**: The payment institution received less money than expected.

<div class="zh-trans">### 2. 短款——收的钱少了</div>

**Symptoms**:
- Channel statement has no record of the transaction
- Internal system shows the transaction as successfully paid

<div class="zh-trans">
**表现**：
- 渠道对账单无记录
- 内部系统交易状态为已成功支付
</div>

**Common Causes**:
- Internal system malfunction incorrectly recording transaction status
- Fund transfer through PBOC (People's Bank of China) clearing system failed to arrive at the receiving channel in time

<div class="zh-trans">
**常见原因**：
- 内部系统故障错误记录了交易状态
- 资金通过人民银行系统划转时未能及时到达来款渠道
</div>

**Resolution**:
1. Initiate a fund request to the receiving channel
2. Prioritize settlement of the merchant's other error-free transactions

<div class="zh-trans">
**处理方式**：
1. 向来款渠道发起请款操作
2. 将商户的其他无差错交易资金进行优先结算
</div>

---

### 3. Data Inconsistency (数据不一致)

**Definition**: Both sides have records but the data fields don't match.

<div class="zh-trans">### 3. 数据不一致</div>

**Examples**:
- Transaction amounts differ between internal records and channel records
- Cost amounts recorded by the payment institution don't match the channel's actual costs
- Other field-level discrepancies

<div class="zh-trans">
**示例**：
- 交易金额不一致
- 支付机构记录的成本金额和渠道实际成本金额不一致
- 其他字段级别的差异
</div>

**Resolution**: Requires collaboration between business and development teams for case-by-case handling. This type is relatively rare.

<div class="zh-trans">**处理方式**：需要业务人员和开发人员配合，根据实际情况进行针对性处理。此类差错较为罕见。</div>

## Special Error Scenarios

### Failed Orders (失败订单)
- Internal status: "Failed" → Channel status: "Success"
- First reconciliation: local data has no matching order
- Resolution: Search by merchant order ID, channel transaction ID, and transaction time in the payment system; import into reconciliation module for secondary reconciliation

<div class="zh-trans">
### 失败订单
- 内部状态："失败" → 渠道状态："成功"
- 首次对账：本地交易数据无此订单
- 处理：按商户订单号、渠道流水号、交易时间在支付系统查找该笔订单，导入对账模块进行二次对账
</div>

### Cross-Day Orders (跨天订单)
- Local transaction date differs from channel statement transaction date
- Same date: not recorded as error
- Different dates: recorded as error for the local transaction date

<div class="zh-trans">
### 跨天订单
- 本地交易日期与渠道对账单交易日期不在同一天
- 日期一致：不记录为差错
- 日期不在同一天：按本地交易日期计入当天差错交易
</div>

## Error Handling Workflow in Payment Institutions

1. Clearing system detects discrepancies → generates error transactions
2. If ANY channel has errors, ALL transactions for that channel are held from settlement
3. Operations staff manually reviews and resolves errors
4. After resolution, clearing system generates settlement files for all transactions of that channel
5. Settlement system processes the complete batch

<div class="zh-trans">
## 支付机构差错处理流程

1. 清分系统检测差异 → 生成差错交易
2. 如果某渠道存在差错，该渠道所有交易都不会生成结算流水
3. 运营人员人工审核和处理差错
4. 差错处理完成后，清分系统对该渠道所有交易生成结算流水
5. 结算系统处理完整批次
</div>

## Related Links

- [[payment-industry/concepts/reconciliation-center|Reconciliation Center (对账中心)]]
- [[payment-industry/concepts/financial-reconciliation|Financial Reconciliation (财务对账)]]
- [[payment-industry/concepts/accounting-system|Accounting System (账务系统)]]
- [[payment-industry/concepts/error-account-processing|Error Account Processing (差错账处理)]]
- [[payment-industry/concepts/clearing-system|Clearing System (清分系统)]]
- [[payment-industry/sources/financial-reconciliation-secrets|Source: Financial Reconciliation Deep Dive]]
- [[payment-industry/sources/error-account-processing-source|Source: Error Account Processing Procedures]]
