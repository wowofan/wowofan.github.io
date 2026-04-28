---
title: Financial Reconciliation
tags: [payment, reconciliation, accounting, ecommerce]
---

# Financial Reconciliation (财务对账)

Financial reconciliation is the process of systematically comparing and verifying transaction records between internal systems and external channels to ensure data accuracy, completeness, and consistency. It is a critical module in payment systems and e-commerce platforms.

<div class="zh-trans">财务对账是系统性地将内部系统与外部渠道之间的交易记录进行比对和核实的过程，确保数据的准确性、完整性和一致性。它是支付系统和电商平台的关键模块。</div>

## Accounting Foundation

In accounting, reconciliation is defined as: regularly or periodically checking and verifying relevant data after recording and before closing accounts, to ensure the authenticity, completeness, and accuracy of accounting records.

<div class="zh-trans">在会计学中，对账的定义是：为了保证账簿记录的真实性、完整性、准确性，在记账以后结账之前，定期或不定期地对有关数据进行检查、核对。</div>

### Three Types of Reconciliation

1. **Voucher Reconciliation (账证核对)**: Compare accounting records with source documents (receipts, invoices, bank transfer records)

2. **Account-to-Account Reconciliation (账账核对)**: Cross-verify related accounting records — general ledger vs. subsidiary ledgers, category totals vs. detail breakdowns

3. **Record-to-Reality Reconciliation (账实核对)**: Verify recorded asset values against actual physical assets

<div class="zh-trans">
### 三种对账类型

1. **账证核对**：将账簿记录与记账凭证（收据、发票、银行转账记录）进行核对

2. **账账核对**：交叉验证有关系的多个账簿记录——总分类账与明细账、分类总额与明细拆分

3. **账实核对**：验证记录的资产数值与实际物理资产是否一致
</div>

## E-commerce Platform Reconciliation

### Three Core Tasks

1. **Channel Reconciliation**: Verify platform transaction data against payment channel settlement statements; match transaction amounts with channel settlement funds

2. **Internal Consistency**: Ensure transaction status and amounts are consistent across all platform subsystems — payment orders match business orders, receipt amounts match order amounts, total receipts match product prices plus shipping

3. **Error Handling**: Include reconciliation and subsequent error/discrepancy resolution workflows

<div class="zh-trans">
### 三大核心任务

1. **渠道对账**：核对平台系统交易数据与支付渠道对账单数据，将交易金额和支付渠道结算资金进行核对

2. **内部一致性**：确保电商平台各系统间交易状态、交易资金一致——支付订单和业务订单状态一致，收款金额和订单金额一致，总收款金额和商品金额、运费金额一致

3. **差错处理**：包含对账和后续的差错处理流程
</div>

### Reconciliation Content Mapping

| Accounting Type | E-commerce Equivalent |
|---|---|
| 账证核对 | Platform transaction orders ↔ Channel statements |
| 账账核对 | System transactions ↔ Channel statements; Self-operated ↔ Third-party merchant data; Wallet balance ↔ Transaction data |
| 账实核对 | Transaction data ↔ Channel received amounts; Settlement data ↔ Actual payments; Orders ↔ Shipped goods |

<div class="zh-trans">
### 对账内容映射

| 会计类型 | 电商对应 |
|---|---|
| 账证核对 | 平台交易订单 ↔ 渠道对账单 |
| 账账核对 | 系统交易 ↔ 渠道对账单；自营 ↔ 第三方商户数据；钱包余额 ↔ 交易数据 |
| 账实核对 | 交易数据 ↔ 渠道收款金额；结算数据 ↔ 实际付款；订单 ↔ 已发货商品 |
</div>

## Reconciliation Module Design

Payment system reconciliation consists of four sequential stages:

<div class="zh-trans">支付系统对账由四个顺序阶段组成：</div>

### Stage 1: Statement Download (账单下载)
Download reconciliation statements from multiple channels (Alipay, WeChat Pay, UnionPay, etc.). Key differences to handle:
- **Download methods** vary by channel (API, SFTP, web portal)
- **Download timing** varies (T+1 morning, different hours per channel)
- **File formats** vary (CSV, TXT, XML, custom formats)

<div class="zh-trans">
### 阶段1：账单下载
从多个渠道下载对账单。需要处理的关键差异：
- **下载方式**因渠道而异（API、SFTP、网页门户）
- **下载时间**不同（T+1上午、各渠道不同时间）
- **文件格式**不同（CSV、TXT、XML、自定义格式）
</div>

### Stage 2: Data Preparation (数据准备)
Normalize channel statement data and local transaction data into a unified format for comparison. Must verify prepared data against raw source data to ensure accuracy.

<div class="zh-trans">
### 阶段2：数据准备
将渠道对账单数据和本地交易数据标准化为统一格式。必须将准备好的数据与原始数据核对以确保准确性。
</div>

### Stage 3: Reconciliation (对账)
Compare each transaction on: merchant order ID, channel transaction ID, transaction time, transaction amount — all orders verified line by line.

<div class="zh-trans">
### 阶段3：对账
逐笔比对商户订单号、渠道流水号、交易时间、交易金额等字段。
</div>

### Stage 4: Error Handling (差错处理)
See [[payment-industry/concepts/reconciliation-error-handling|Reconciliation Error Handling (差错处理)]] for detailed error categories and resolution methods.

<div class="zh-trans">
### 阶段4：差错处理
详见 [[payment-industry/concepts/reconciliation-error-handling|差错处理]] 了解详细差错类别和处理方法。
</div>

## The "Iceberg" Value Model

Reconciliation module value is like an iceberg: under normal operations, only the tip is visible. When discrepancies occur, the full value emerges — automated detection saves finance/operations staff time, handles volumes impossible for manual processing, and catches errors before customer complaints.

<div class="zh-trans">对账模块的价值如同冰山：业务正常运行时只显示海面上的部分。当差错发生时，完整价值才显现——自动化检测释放财务/运营人员时间，处理人工无法完成的交易量，在客户投诉前发现差错。</div>

## Related Links

- [[payment-industry/concepts/fund-settlement-compliance|Fund Settlement Compliance (资金结算合规)]]
- [[payment-industry/concepts/reconciliation-center|Reconciliation Center (对账中心)]]
- [[payment-industry/concepts/accounting-system|Accounting System (账务系统)]]
- [[payment-industry/concepts/reconciliation-error-handling|Reconciliation Error Handling (差错处理)]]
- [[payment-industry/concepts/clearing-system|Clearing System (清分系统)]]
- [[payment-industry/concepts/payment-gateway|Payment Gateway (支付网关)]]
- [[payment-industry/sources/financial-reconciliation-secrets|Source: Financial Reconciliation Deep Dive]]
