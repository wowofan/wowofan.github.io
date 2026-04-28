---
title: "Source: Error Account Processing Procedures"
tags: [source, accounting, error-handling, reversal, correction]
date: 2026-04-28
---

# Source: Error Account Processing Procedures

> 差错帐处理是支付系统设计中查漏补缺的一环 — Detailed procedures for same-day reverse transactions, same-day single-side write-offs, and next-day corrections in payment accounting systems.

<div class="zh-trans">来源文章：差错帐处理是支付系统设计中查漏补缺的一环——支付账务系统中当日反交易、当日单边抹账和隔日冲正的详细操作规程。</div>

## Source Information

- **Topic**: Error account processing procedures in payment systems
- **Content**: Business validation rules, system data impact, and operational flows for three correction methods
- **Original File**: `raw/documents/error-account-processing-reverse-writeoff-correction.md`

## Key Concepts Extracted

### Concepts
1. [[payment-industry/concepts/error-account-processing|Error Account Processing (差错账处理)]] — Three correction methods with full validation rules, system data impact, and mutual exclusion constraints

## Summary of Content

The article covers three accounting correction methods:

1. **Same-day Reverse Transaction (当日反交易)** — Erases the entire voucher's accounting entries on the same day; no new entries created; original entries hidden from users
2. **Same-day Single-side Write-off (当日单边抹账)** — Corrects specific entries on one side (debit or credit); marks originals as deleted; creates blue-letter entries to the correct target account
3. **Next-day Correction (隔日冲正)** — Corrects T-day entries after T+1; produces both red-letter (reversal) and blue-letter (correction) entries visible to users

All three methods share the principle of **not syncing to the reconciliation center** and have strict mutual exclusion constraints.

## Related Links

- [[payment-industry/concepts/error-account-processing|Error Account Processing (差错账处理)]]
- [[payment-industry/concepts/accounting-system|Accounting System (账务系统)]]
- [[payment-industry/concepts/reconciliation-error-handling|Reconciliation Error Handling (差错处理)]]
