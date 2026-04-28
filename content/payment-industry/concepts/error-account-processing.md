---
title: Error Account Processing
tags: [payment, accounting, error-handling, reversal, correction]
---

# Error Account Processing (差错账处理)

Error account processing is the mechanism for correcting accounting discrepancies in payment systems. It encompasses three distinct operational procedures that differ by timing and scope: same-day reverse transaction, same-day single-side write-off, and next-day correction.

<div class="zh-trans">差错账处理是支付系统中纠正账务差异的机制。它包含三种不同的操作程序，在时间和范围上有所区别：当日反交易、当日单边抹账和隔日冲正。</div>

## Three Correction Methods Overview

| Method | Timing | Scope | New Entries | Visible to Users |
|---|---|---|---|---|
| Same-day Reverse Transaction | T day only | Entire voucher set | None | No (marked deleted) |
| Same-day Single-side Write-off | T day only | Selected entries (one side) | Blue-letter entries only | Original hidden, new visible |
| Next-day Correction | After T day | Selected entries (one side) | Red + Blue entries | Yes (red-letter visible) |

<div class="zh-trans">
## 三种纠正方法概览

| 方法 | 时效 | 范围 | 新分录 | 用户可见 |
|---|---|---|---|---|
| 当日反交易 | 仅T日 | 整套凭证 | 无 | 否（标记删除） |
| 当日单边抹账 | 仅T日 | 选定分录（单边） | 仅蓝字分录 | 原始隐藏，新生成可见 |
| 隔日冲正 | T日之后 | 选定分录（单边） | 红字+蓝字分录 | 是（红字可见） |
</div>

---

## 1. Same-day Reverse Transaction (当日反交易)

### Concept

Erases the **entire set** of accounting entries and journal entries produced by an initial voucher and all its subsequent business registrations on the same day. Applicable only when all entries in the set were created on the current day.

<div class="zh-trans">### 概念

把当日初始凭证下所有后续业务登记（包括该初始凭证本身）所产生的账务流水和会计分录整套全部抹掉。适用场景特殊，特别是对于批量销帐类业务，慎用。

进行反交易处理后，如该初始凭证下存在未销帐的挂帐凭证，也不允许对其进行后续销帐业务登记处理。</div>

### Business Validation Rules

1. **Current-day only**: The voucher must have been generated on the current day
2. **All finalized**: The voucher and all subsequent registration vouchers must have status "verified and processed"
3. **No prior correction**: Cannot reverse a voucher that has already been next-day corrected
4. **Mutual exclusion**: A reversed voucher cannot subsequently be corrected
5. **Core validation**: Must pass accounting core business validation

<div class="zh-trans">
### 业务校验规则

1. 被反交易凭证必须是当前日所产生的
2. 被反交易凭证以及其后续其他业务登记凭证状态必须全部是复核通过并处理结束
3. 已经被隔日冲正过业务凭证不能被反交易
4. 已被反交易过的业务凭证不允许被冲正
5. 补偿校验，必须通过会计核心业务校验
</div>

### System Data Impact

| Aspect | Behavior |
|---|---|
| Debit/Credit | Both empty |
| Amount | 0 |
| Account balance | Reversed (updated in opposite direction) |
| New entries | **None** — only marks original as deleted |
| New red/blue entries | **None** |
| Reconciliation center sync | **Not required** |
| Original entries visibility | Hidden from front-end users |
| Audit trail | Reverse transaction log is recorded |

<div class="zh-trans">
### 系统数据反映

- 会计平台中借贷方均为空，发生额为0
- 不产生新的账务流水，只在原流水上做抹账标记并反向更新帐户余额
- 被抹账的分录所对应的账务流水至少对前台用户不可见
- 不产生新的红、蓝字分录
- 对于红字或打上抹账标志的账务流水以及分录都不做更新
- **不需要同步对帐中心流水**
- 反交易成功后账户明细和分录都将不体现，但记录反交易日志
</div>

---

## 2. Same-day Single-side Write-off (当日单边抹账)

### Concept

Corrects **specific entries** (one side only — debit or credit) on the same day they were created. The erroneous entry is marked as deleted, and a new blue-letter entry redirects the funds to the correct target account. Multiple write-offs are allowed on the same voucher, provided directions are consistent.

<div class="zh-trans">### 概念

针对当日复核通过并处理结束，而由于登记错误部分记账操作是错误的，可以针对所产生的分录进行当日单边抹账处理。

可对当日凭证做多次单边抹账处理，所达到的目的是将被抹账的分录所对应的款项转至指定的正确目标户，该凭证产生蓝字分录；允许多对多抹账，但方向必须一致。</div>

### Business Validation Rules

1. **Single-side only**: Can only write off one side (debit or credit), with at least one entry and a target account
2. **Current-day**: Entries must be from the current day
3. **Same voucher**: All written-off entries must belong to the same business voucher
4. **Same business code**: All written-off entries must share the same business code
5. **Verified status**: The voucher must be verified and fully processed
6. **No prior correction**: The original voucher must not have been next-day corrected
7. **No prior reversal**: The original voucher must not have been reversed
8. **Direction match**: Written-off entries and new blue-letter entries must have the same direction
9. **Amount match**: Total written-off amount must equal total blue-letter amount
10. **Red-letter exclusion**: Red-letter entries cannot be written off
11. **No double write-off**: Already written-off entries cannot be written off again
12. **Core validation**: Must pass accounting core business validation

<div class="zh-trans">
### 业务校验规则

1. 必须是单边抹账，即只能抹借贷一方
2. 被抹账分录必须是当日所产生的
3. 被抹账分录必须归属于同一业务凭证
4. 被抹账分录业务代码必须一致
5. 被抹账分录所属的业务凭证状态必须是复核通过并处理结束
6. 原始业务凭证及其后续业务登记凭证不能已被隔日冲正过
7. 原始业务凭证不能已被反交易
8. 所抹账的分录必须与目标户所产生的蓝字分录方向一致
9. 所抹账的分录总额必须与蓝字分录总额一致
10. 红字分录不允许被抹账
11. 已抹账的分录不允许被抹账
12. 补偿校验，必须通过会计核心业务校验
</div>

### System Data Impact

| Aspect | Behavior |
|---|---|
| Source account | Entries marked as deleted, balance reversed |
| Target account | New blue-letter entries created |
| New red-letter entries | **None** |
| Business code | New entries inherit original business code |
| Entry direction | Blue-letter entries match written-off direction |
| Reconciliation center sync | **Not required** |
| Original visibility | Hidden from front-end users |

<div class="zh-trans">
### 系统数据反映

- 源帐户：分录标记删除，余额反向更新
- 目标帐户：产生蓝字分录
- 不产生红字账务流水，只在原流水上做抹账标记
- 蓝字分录的业务代码与被抹账分录一致
- 蓝字分录的方向与被抹账分录方向一致
- **不需要同步对帐中心流水**
- 被抹账的分录对前台用户不可见
</div>

### Operational Flow

```
Select entries to write off → Mark as deleted → Reverse source account balance
                                        ↓
                          Create blue-letter entries → Update target account
```

<div class="zh-trans">
### 操作流程

选择要抹账的分录 → 标记删除 → 反向更新源帐户余额
                                    ↓
                    创建蓝字分录 → 更新目标帐户
</div>

---

## 3. Next-day Correction (隔日冲正)

### Concept

Performs the same business function as same-day single-side write-off, but applies to entries from a **previous day** (T day, executed on T+1 or later). Unlike same-day methods, this generates **both red-letter (reversal) and blue-letter (correction) entries**, making the correction fully visible in the audit trail.

<div class="zh-trans">### 概念

业务目的同当日单边抹账，不同的是必须在T日后方可对T日的分录进行冲正。可对T日凭证做多次冲正处理，目的是将被冲正的分录所对应的款项转至指定的正确目标户，该凭证产生红、蓝字分录。允许多对多冲正，但方向必须一致。</div>

### Business Validation Rules

1. **Single-side only**: Can only correct one side (debit or credit)
2. **Entries from target day**: The entries being corrected must be from the specified T day
3. **Same voucher**: All corrected entries must belong to the same business voucher
4. **Same business code**: All corrected entries must share the same business code
5. **Verified status**: The voucher must be verified and fully processed
6. **No prior reversal**: The original voucher must not have been reversed
7. **Direction match**: Corrected entries and new blue-letter entries must have the same direction
8. **Amount match**: Total corrected amount must equal total blue-letter amount
9. **Red-letter exclusion**: Red-letter entries cannot be corrected
10. **Written-off exclusion**: Already written-off entries cannot be corrected
11. **No double correction**: Already corrected entries cannot be corrected again
12. **Core validation**: Must pass accounting core business validation

<div class="zh-trans">
### 业务校验规则

1. 必须是单边冲正，即只能冲正借贷一方
2. 被冲正分录必须是当前日所产生的（指冲正操作发生日）
3. 被冲正分录必须归属于同一业务凭证
4. 被冲正分录业务代码必须一致
5. 被冲正分录所属的业务凭证状态必须是复核通过并处理结束
6. 原始业务凭证不能已被反交易
7. 所冲正的分录必须与目标户蓝字分录方向一致
8. 所冲正的分录总额必须与蓝字分录总额一致
9. 红字分录不允许被冲正
10. 已被抹账的分录不允许被冲正
11. 已被冲正的分录不允许被冲正
12. 补偿校验，必须通过会计核心业务校验
</div>

### System Data Impact

| Aspect | Behavior |
|---|---|
| Source account | Red-letter entry reverses the original |
| Target account | Blue-letter entry redirects funds |
| New entries | **Both red-letter and blue-letter** |
| Red-letter visibility | **Visible** to front-end users |
| Business code | New entries inherit original business code |
| Entry direction | Red reverses, blue matches original direction |
| Reconciliation center sync | **Not required** |

<div class="zh-trans">
### 系统数据反映

- 产生红字账务流水，前台用户可见
- 红字分录冲销原始分录，蓝字分录重定向资金
- 红、蓝字分录的业务代码与被冲正分录一致
- 红字分录方向与被冲正分录方向相反，蓝字方向一致
- **不需要同步对帐中心流水**
</div>

### Key Difference from Same-day Methods

The critical distinction is that next-day correction produces **red-letter entries** that are visible to users, creating a complete audit trail. Same-day methods simply hide erroneous entries without visible reversal markers.

<div class="zh-trans">### 与当日方法的关键区别

隔日冲正的关键区别在于产生**红字分录**且对用户可见，形成完整的审计轨迹。当日方法则直接隐藏错误分录，不产生可见的冲销标记。</div>

---

## Mutual Exclusion Rules

The three methods have strict mutual exclusion constraints:

```
                    ┌──────────────────────────┐
                    │  Same-day Reverse        │
                    │  (当日反交易)              │
                    │  ↔ blocks all others     │
                    └──────────────────────────┘
                              ↕ mutual exclusion
                    ┌──────────────────────────┐
                    │  Next-day Correction      │
                    │  (隔日冲正)                │
                    │  ↔ blocks reversal        │
                    └──────────────────────────┘
                              ↕ mutual exclusion
                    ┌──────────────────────────┐
                    │  Same-day Write-off       │
                    │  (当日单边抹账)            │
                    │  → entries blocked from   │
                    │    next-day correction    │
                    └──────────────────────────┘
```

- A reversed voucher **cannot** be corrected
- A corrected voucher **cannot** be reversed
- A written-off entry **cannot** be next-day corrected
- Red-letter entries **cannot** be written off or corrected

<div class="zh-trans">
## 互斥规则

三种方法有严格的互斥约束：

- 被反交易的凭证不能再冲正
- 被冲正的凭证不能再反交易
- 被抹账的分录不能再隔日冲正
- 红字分录不允许被抹账或冲正
</div>

## Related Links

- [[payment-industry/concepts/reconciliation-center|Reconciliation Center (对账中心)]]
- [[payment-industry/concepts/accounting-system|Accounting System (账务系统)]]
- [[payment-industry/concepts/financial-reconciliation|Financial Reconciliation (财务对账)]]
- [[payment-industry/concepts/reconciliation-error-handling|Reconciliation Error Handling (差错处理)]]
- [[payment-industry/concepts/clearing-system|Clearing System (清分系统)]]
- [[payment-industry/sources/error-account-processing-source|Source: Error Account Processing Procedures]]
