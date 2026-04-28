---
title: Reconciliation Center
tags: [payment, reconciliation, clearing, settlement, bank-balance]
---

# Reconciliation Center (对账中心)

The reconciliation center is the core module in payment systems that performs clearing reconciliation — comparing accounting system entries with bank clearing records to ensure consistency between internal account balances and actual bank account balances.

<div class="zh-trans">对账中心是支付系统的核心模块，执行清算对账——将账务系统记录与银行清算记录进行比对，确保内部账户余额与实际银行账户余额的一致性。</div>

## Fundamentals

### What is Fund Reconciliation?

In accounting: Checking and verification of account records to ensure vouchers match records, records match records, and records match reality.

In payment institutions: Conducted at the reconciliation center, comparing saved accounting entries with bank-returned clearing records and files. Ensures consistency between system accounting data and bank clearing data, and that daily expected vs. actual amounts for each provision-fund bank account match.

<div class="zh-trans">### 什么是资金对账？

会计定义：为保证账簿记录正确性而进行的有关账项核对工作，做到账证相符、账账相符、账实相符。

支付机构定义：在对账中心进行，将系统保存的账务流水与银行返回的清算流水和清算文件进行对账，核对系统账务数据与银行清算数据的一致性，保证各备付金银行账户每日预计发生额与实际发生额一致。</div>

### Reconciliation Center Role

- **Primary responsibility**: Reconcile bank clearing records with payment system accounting entries
- **Goal**: Verify that actual bank account balance changes match internal account balance changes
- **Data flow**: Receives inputs from both **Accounting System** and **Clearing System**
- **Output**: Matched records enter historical libraries; unmatched records require manual processing

<div class="zh-trans">
### 对账中心作用

- **主要职责**：勾兑银行清算流水与支付系统入账流水
- **目标**：验证银存实际账户余额变化与支付系统内部户余额变化是否平衡
- **数据流**：接收账务系统和清算系统的数据输入
- **输出**：匹配记录进入历史库；不匹配记录需人工处理
</div>

## Clearing Reconciliation System

All financial services provided by payment companies are built upon the bank fund system. Internal account funds correspond one-to-one with bank deposit funds. To ensure correct conversion between real fund accounts and virtual accounts, payment companies must perform fund reconciliation with banks.

### Fund Inflow Reconciliation (资金流入对账)

Bank-controlled timing: Bank notifies payment institutions of recharge instructions in real-time, then settles into the payment institution's receiving account after daily aggregation, providing a settlement file.

**Mismatch scenarios:**

| Scenario | Description | Treatment |
|---|---|---|
| Bank records > System records | Bank settled more than business occurred | Temporary suspense account, investigate |
| Bank records < System records | Bank settled less than business occurred | Potential fund loss, temporary suspense, investigate |

<div class="zh-trans">
### 资金流入对账

银行控制清算与对账时间：银行实时通知充值指令，每日汇总后入账并提供清算文件。

**不符场景：**

| 场景 | 描述 | 处理 |
|---|---|---|
| 银行明细多 | 银行入账多于业务发生 | 临时挂账处理，查明原因 |
| 银行明细少 | 银行入账少于业务发生 | 可能资金损失，临时挂账处理，查明原因 |
</div>

### Fund Outflow Reconciliation (资金流出对账)

Bank-controlled timing: Payment companies batch withdraw requests to banks, but results take time to return from the bank.

**Failed withdrawals**: Bank provides failure settlement files, and payment companies directly refund customer accounts — **not processed at reconciliation center**.

<div class="zh-trans">
### 资金流出对账

银行控制清算与对账时间：支付公司批量发起提现请求，银行结果延迟返回。

**提现失败**：银行提供失败清算文件，支付公司直接回充客户账户——不在对账中心处理。
</div>

## Reconciliation Content and Data Sources

### Two-Step Process

**Step 1**: Reconcile accounting entries with clearing records
- Purpose: Ensure bank processing results match system business processing results for each order

**Step 2**: Reconcile reconciliation summary confirmation with bank statements
- Purpose: Verify through balance rolling that bank processing results match actual cleared funds

<div class="zh-trans">
### 两步对账

**步骤1**：入账流水和清算流水核对
- 目的：保证每笔订单银行处理结果与系统业务处理结果一致

**步骤2**：对账汇总确认单和银行对账单核对
- 目的：通过轧余额等方式核对银行处理结果与实际清算资金一致
</div>

## Reconciliation Logic

The reconciliation center supports three matching patterns:

### 1. One-to-One Reconciliation (一对一)

**Applicable when**: One accounting entry ↔ one bank record

**Matching standard**: `Clearing Channel + Order No. + Amount` OR `Bank Name + Business Code + Order No. + Amount`

**Business types** (with business codes):
- Withdrawal success: 500401
- Certified withdrawal: 500402
- Loan repayment: 500404
- Cartoon withdrawal: 500403
- Personal online banking recharge: 400301
- Enterprise online banking recharge: 400302
- VISA: 400314
- Wanghui-E: 400315
- Cartoon recharge: 400304
- Loan: 400307
- Bank-enterprise linked withdrawal: 500405
- Credit card repayment withdrawal: 500407
- Backend forced withdrawal: 500406
- COD
- Branch payment

**Result handling**:
| Bank Record | Accounting Entry | Amount | Result |
|---|---|---|---|
| ✓ | ✓ | Equal | Success (marked) |
| ✓ | ✓ | Unequal | Amount mismatch (bank record marked) |
| ✓ | ✗ | — | Bank excess (bank record marked) |
| — | ✓ | — | System excess |

<div class="zh-trans">
### 1. 一对一对账

**适用场景**：一条入账流水 ↔ 一条银行清算流水

**对账标准**：`清算通道 + 订单号 + 金额` 或 `银行名称 + 业务代码 + 订单号 + 金额`

**业务类型**（含业务代码）：提现成功(500401)、认证提现(500402)、还贷(500404)、卡通提现(500403)、个人网银充值(400301)、企业网银充值(400302)、VISA(400314)、网汇e(400315)、卡通充值(400304)、贷款(400307)、银企互联提现(500405)、信用卡还款提现(500407)、后台强制提现(500406)、COD、网点支付
</div>

### 2. Many-to-Many Reconciliation (多对多)

**Applicable when**: Multiple accounting entries with same order/channel/code/amount ↔ multiple bank records

**Matching standard**: Same as one-to-one
**Business types**:
- Recharge return: 410401
- Bank-enterprise linked recharge return: 410402
- Motopay recharge return: 410403

**Principle**: First-come, first-matched

<div class="zh-trans">
### 2. 多对多对账

**适用场景**：入账流水多条（相同订单号、清算渠道、金额、业务代码）↔ 银行清算流水多条

**业务类型**：充退(410401)、银企互联充退(410402)、Motopay充退(410403)

**原则**：先到的先对
</div>

### 3. One-to-Many Reconciliation (一对多)

**Applicable when**: Multiple accounting entries ↔ one bank record

**Business types** (cross-border acquisition):
- Cross-border acquisition forex deduction: 520101
- Forex gain to recharge account: 400319

**Logic**:
- If 2 × 520101 entries exist vs. 1 × 520101 bank record: Sum the 2 entries and compare
- If 1 × 520101 + 1 × 400319 vs. 1 × 520101: Compare difference with bank record

<div class="zh-trans">
### 3. 一对多对账

**适用场景**：多条入账流水 ↔ 一条银行清算流水

**业务类型**（境外收单）：境外收单购汇扣款(520101)、购汇益回补购汇账户(400319)

**逻辑**：
- 2条520101对1条520101：将2条金额加和后比对
- 1条520101 + 1条400319对1条520101：将2条金额之差比对
</div>

### 4. Internal Entry Write-Off (内部流水购销)

**Purpose**: Handle reverse entries (e.g., withdrawal → refund) without re-matching with bank records

**Rule**: For non-cancelled entries with same bank, order number, equal amount, but opposite business codes — write off automatically

**Scope**:
- One-to-one: Withdrawal
- Many-to-many: Recharge return

**Timing**:
- Real-time: Reverse entries written off immediately
- End-of-day balance check: Re-process any unwritten entries

**Key constraint**: Entries with opposite codes but unequal amounts cannot be written off — requires investigation and manual correction

<div class="zh-trans">
### 4. 内部流水购销

**目的**：处理反向流水（如提现→退款）而不需重新与银行流水对账

**规则**：未勾销状态下，同一银行、订单号、金额相等但业务代码相反的正向流水自动勾销

**范围**：一对一（提现）、多对多（充退）

**时机**：
- 实时：反向流水立即购销
- 日终轧账：再次处理未购销流水

**约束**：业务代码相反但金额不等无法购销——需调查并人工修正
</div>

## Transaction Flow Management

### Reconciliation Summary Confirmation (对账汇总确认单)

Main module for verifiers to confirm reconciliation results and advance matched records.

**Processing by status**:

| Status | Action |
|---|---|
| Success | Confirm → enters historical libraries; source records deleted |
| Amount mismatch | Manual correction (modify or delete) → re-reconcile |
| Bank excess | Classify and suspend → subsequent write-off confirmation |

**Critical validation**: Before entering historical libraries, must verify total bank clearing amount equals total accounting amount to prevent duplicate reconciliation from multiple operators.

<div class="zh-trans">
### 对账汇总确认单

复核员确认对账结果并推进匹配记录的主模块。

**按状态处理**：

| 状态 | 操作 |
|---|---|
| 成功 | 确认→进入历史库；源记录删除 |
| 金额不等 | 人工修正（修改或删除）→重新对账 |
| 银行多账 | 分类并挂账→后续销账确认 |

**关键校验**：进入历史库前，必须验证清算流水总额等于入账流水总额，防止多操作员重复对账。
</div>

### Flow Classification and Suspension (流水分类和分类汇总挂账)

**Purpose**: Handle bank excess records where funds have cleared but not entered accounting system

**Process**:
1. **Classify**: Operator modifies business code for excess records (must be suspendable type: business type 7)
2. **Suspend**: Based on business code, determines pending income or pending expense suspension
3. **Voucher registration**: Creates suspension voucher with negative amount entry
4. **Auto-reconciliation**: System creates clearing record and auto-reconciles

**Suspendable business codes**:
- 700101: Other payables (其他应付款)
- 700102: Other receivables (其他应收款)
- 700103: Bank error (银行错账)
- 700104: Unconfirmed settlement (未确认结汇款)
- 700105: Offline remittance (线下汇款)
- 700106: Unconfirmed return (未确认退票)
- 700107: Unconfirmed receipt (未确认收款)
- 700108: Unconfirmed payment (未确认支出款)

<div class="zh-trans">
### 流水分类和分类汇总挂账

**目的**：处理银行多账——资金已清算但未入账务系统

**流程**：
1. **分类**：操作员修改多账流水的业务代码（须为可挂账类型：业务类型7）
2. **挂账**：根据业务代码判断待查收入或待查支出挂账
3. **凭证登记**：创建挂账凭证，产生负值入账流水
4. **自动对账**：系统在清算流水创建记录并自动对账

**可挂账业务代码**：700101其他应付款、700102其他应收款、700103银行错账、700104未确认结汇款、700105线下汇款、700106未确认退票、700107未确认收款、700108未确认支出款
</div>

### Write-Off Confirmation (销账确认)

**Pending income write-off**: Original voucher debit (bank account) bank name carried forward to all subsequent write-off vouchers

**Business rules**:
1. Original pending income/expense voucher must be valid
2. Original voucher must be verified and processed
3. Original voucher must not already be written off
4. Write-off total ≤ original amount and > 0
5. Credit side must be internal account (for income) / Debit side must be internal account (for expense)

**Differential handling**: If write-off amount < original amount, system automatically re-suspends the difference

<div class="zh-trans">
### 销账确认

**待查收入销账**：原凭证借方（银存账户）银行名称递沿至所有后续销账凭证

**业务规则**：
1. 原待查收入/支出挂账凭证必须合法
2. 原凭证必须已复核通过并处理完毕
3. 原凭证不能已被销账
4. 销账总额≤原凭证发生额且>0
5. 贷方必须是内部户（收入）/ 借方必须是内部户（支出）

**差额处理**：销账金额<原凭证金额时，系统自动将差额重新挂账
</div>

## Record Management

### Clearing Record Management (清算流水管理)

**Query**: Bank name, business code, bank date (required)

**Modify**: Batch modification for records in initial/amount mismatch/excess/success states (not suspended)

**Delete**: Batch deletion for same states as modify (not suspended)

**Add**: Manual entry of clearing records (for exceptions like return tickets without reconciliation)

### Accounting Entry Management (入账流水管理)

**Query**: Bank name, business code, entry date (required); business system serial no.; accounting serial no.

**Constraints**: Query and download only — **modification and deletion prohibited** to prevent human interference

**Write-off entries**: After reconciliation, automatically written-off entries can be queried by selecting "written off" status; these do not enter historical libraries and are periodically cleaned

### Historical Record Management (历史流水管理)

**Separate libraries**: Historical accounting entries and historical clearing records

**Query**: Joint or separate query; time interval ≤ 7 days

**Constraints**: Query and download only — **modification and deletion prohibited**

<div class="zh-trans">
## 记录管理

### 清算流水管理
- **查询**：银行名称、业务代码、银行日期（必填）
- **修改**：初始/金额不等/多账/成功状态可批量修改（已挂账除外）
- **删除**：同修改状态可批量删除（已挂账除外）
- **新增**：手动录入清算记录（如退票等不经对账的异常）

### 入账流水管理
- **查询**：银行名称、业务代码、入账日期（必填）；业务系统流水号；账务流水号
- **约束**：仅查询和下载——**禁止修改和删除**以防人为干扰
- **购销流水**：对账后自动购销的流水可通过"已购销"状态查询；不进历史库，定时清理

### 历史流水管理
- **分离库**：历史入账流水和历史清算流水
- **查询**：联合或单独查询；时间间隔≤7天
- **约束**：仅查询和下载——**禁止修改和删除**
</div>

## Bank Balance Management

### Bank Balance Recording (银行余额登记)

**Process**:
1. Select date and bank account → save
2. Creates **temporary balance**
3. Not visible in queries until verified
4. **Daily batch (1:15 AM)**: Automatically carries forward previous day's verified balance to next day's temporary balance

### Bank Balance Import/Verification (银行余额导入)

**Template**: Excel format with bank balance

**Verification logic**:
1. Check for existing temporary balance by account
2. Reject if no temporary balance found
3. Reject if multiple temporary balances for same account (abnormal)
4. Compare temporary balance vs. imported balance
5. If equal: Write to actual balance, mark as verified, delete temporary balance
6. If unequal: Verification failed, operator investigation needed

### Bank Balance Query (银行余额查询)

**Query conditions**: Bank name, bank account, account status, bank date, balance status

**Account status**: Normal, abolished, closed

**Balance status**: Not recorded (N), Recorded (A), Verified (Y)

<div class="zh-trans">
## 银行余额管理

### 银行余额登记
1. 选择日期和银行账户→保存
2. 创建**临时余额**
3. 复核前不可见
4. **每日批处理（凌晨1:15）**：自动将前日已复核余额带入下日临时余额

### 银行余额导入/复核
- **模板**：Excel格式
- **校验逻辑**：检查临时余额→拒绝无临时余额/多个临时余额→比对临时余额与导入余额→相等则写入实际余额并标记已复核、删除临时余额→不等则复核失败需调查

### 银行余额查询
**查询条件**：银行名称、银行账户、账户状态、银行日期、余额状态

**账户状态**：正常、废除、销户

**余额状态**：未录入(N)、已录入(A)、已复核(Y)
</div>

## Internal Account Operations

### Internal Account Posting (内部账户登账)

**Purpose**: Non-bank pending internal accounts (settlement funds, interest, fees); transition account surplus after failed multi-member transfers

**Business rules**:
1. Must be one-debit-one-credit
2. Debit and credit accounts must be different
3. Amount must be > 0
4. Neither side can be a write-off account

**Reconciliation sync**: **Not required**

### Pending Income/Expense Suspension (待查收入/支出挂账)

**Purpose**: Register bank pending income/expense for daily settlement operations

**Business rules**:
1. Must be one-debit-one-credit
2. Debit and credit accounts must be different
3. Amount must be > 0
4. **Pending income**: Debit must be bank account, Credit must be write-off account
5. **Pending expense**: Credit must be bank account, Debit must be write-off account

**Reconciliation sync**: **Not required**

### Pending Income/Expense Confirmation (待查收入/支出确认)

**Purpose**: Write off pending income/expense vouchers

**Business rules**:
1. Original pending voucher must be valid
2. Original voucher must be verified and processed
3. Original voucher must not already be written off
4. Write-off total ≤ original amount and > 0
5. **Income confirmation**: Credit side must be internal account
6. **Expense confirmation**: Debit side must be internal account

**Differential handling**: Automatic re-suspension for unbalanced amounts

<div class="zh-trans">
## 内部账户操作

### 内部账户登账
**用途**：非银行待查类内部账户（清算款、利息、手续费）；多会员转账失败后过渡户剩余金额

**业务规则**：一借一贷、借贷方不一致、金额>0、不允许任一方为销账账户

**对账同步**：不需要

### 待查收入/支出挂账
**用途**：登记银行待查收入/支出

**业务规则**：一借一贷、借贷方不一致、金额>0、待查收入借方银存贷方销账、待查支出贷方银存借方销账

**对账同步**：不需要

### 待查收入/支出确认
**用途**：销账待查收入/支出凭证

**业务规则**：原凭证合法且已复核未销账、销账总额≤原金额且>0、收入确认贷方内部户、支出确认借方内部户

**差额处理**：自动将差额重新挂账
</div>

## Exception Data Recovery

### Anomaly Types

1. **Duplicate payment**: Same internal order paid two or more times
2. **Payment failed, amount mismatch**: Buyer paid amount ≠ transaction amount (drop order scenario)
3. **Payment succeeded, amount mismatch**: Merchant success, backend success, buyer paid, but amounts differ

<div class="zh-trans">### 异常类型

1. **重复支付**：同一内部订单支付两次以上
2. **支付失败金额不等**：买家支付金额≠交易金额（掉单场景）
3. **支付成功金额不等**：商户成功、后台成功、买家已付款，但金额不等
</div>

### Recovery Logic

**Principle**: Based on merchant success orders

| Merchant Status | Backend Status | Action |
|---|---|---|
| Success | Initial or Failed | Change backend to Success |
| Success | — | No change (time difference) |
| — | Success | No change |

**Non-duplicate recovery**: T+1 recover T-day orders, no subsequent re-downloading of T-day data

**Time difference**: Bank day-end cut times vary (not 24:00), causing misalignment between T-day merchant records and backend T-day (00:00-24:00) records

**Relationship formula**:
```
Merchant data - (Merchant has, Backend has not) + (Merchant has not, Backend has) = Backend data
```

<div class="zh-trans">### 恢复逻辑

**原则**：以商户成功订单为准

| 商户状态 | 后台状态 | 操作 |
|---|---|---|
| 成功 | 初始或失败 | 更改后台为成功 |
| 成功 | — | 不变（时间差） |
| — | 成功 | 不变 |

**不重复恢复**：T+1日恢复T日订单，不再下载T日数据二次恢复

**时间差异**：银行日切时间不统一（非24:00），导致T日商户记录与后台T日记录错位

**关系公式**：商户数据 - (商户有后台无) + (商户无后台有) = 后台数据
</div>

## Complete Workflow

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Reconciliation Center                        │
├─────────────────────────────────────────────────────────────────────┤
│  1. Import Clearing Records (Bank) + Accounting Entries (System)    │
│                              ↓                                       │
│  2. Reconciliation Logic (1:1 / M:N / 1:M)                          │
│                              ↓                                       │
│  3. Internal Write-Off (Reverse entries auto-cancelled)            │
│                              ↓                                       │
│  4. Summary Confirmation                                             │
│                              ↓                                       │
│     ┌─────────────┬─────────────┬─────────────┐                    │
│     │   Success   │  Mismatch   │   Excess    │                    │
│     └──────┬──────┴──────┬──────┴──────┬──────┘                    │
│            ↓               ↓               ↓                         │
│      Historical     Manual       Classify &                         │
│      Libraries      Correction    Suspend                            │
│                                      ↓                              │
│                               Write-off Confirmation                 │
│                                      ↓                              │
│                               Historical Libraries                    │
└─────────────────────────────────────────────────────────────────────┘
```

## Related Links

- [[payment-industry/concepts/fund-settlement-compliance|Fund Settlement Compliance (资金结算合规)]] — regulatory compliance
- [[payment-industry/concepts/mix-system|Mix System (Mix系统)]] — clearing command processing
- [[payment-industry/concepts/financial-reconciliation|Financial Reconciliation (财务对账)]]
- [[payment-industry/concepts/accounting-system|Accounting System (账务系统)]]
- [[payment-industry/concepts/clearing-system|Clearing System (清分系统)]]
- [[payment-industry/concepts/reconciliation-error-handling|Reconciliation Error Handling (差错处理)]]
- [[payment-industry/concepts/error-account-processing|Error Account Processing (差错账处理)]]
- [[payment-industry/sources/reconciliation-center-source|Source: Reconciliation Center and Clearing Reconciliation System]]
