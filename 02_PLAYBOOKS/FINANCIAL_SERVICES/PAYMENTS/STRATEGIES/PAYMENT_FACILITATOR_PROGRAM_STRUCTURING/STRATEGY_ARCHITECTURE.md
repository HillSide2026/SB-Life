---
id: 02_playbooks__financial_services/payments__strategies__payment_facilitator_program_structuring__strategy_architecture_md
title: Strategy Architecture: Payment Facilitator Program Structuring (Canada)
owner: ML1
status: draft
created_date: 2026-02-27
last_updated: 2026-02-27
tags: []
---

# Strategy Architecture: Payment Facilitator Program Structuring (Canada)

## 1. Program Decomposition Framework

Every PayFac program must be decomposed into:

**Contracting Layer**
- Merchant agreement
- Sponsor-bank agreement
- Sub-merchant terms

**Functional Layer**
- Authorization
- Clearing
- Settlement
- Payout

**Funds Control Layer**
- Timing control
- Reserve mechanics
- Chargeback waterfall
- Liquidity buffer

**Governance Layer**
- AML controls
- Safeguarding controls
- Incident escalation
- Board oversight

## 2. Regulatory Mapping Stack

**Layer A — AML / MSB Classification**
Under PCMLTFA:
- Does the PayFac receive funds?
- Does it transmit funds?
- Is it dealing in virtual currency?
- Does it operate in/into Canada?

Failure to properly classify -> unregistered MSB exposure.

**Layer B — RPAA Function Mapping**
Under RPAA:
- Does the PayFac perform authorization?
- Does it transmit?
- Does it hold end-user funds?
- Does it control settlement instructions?

If holding funds -> safeguarding model required.

**Layer C — Deposit-Taking Screening**
Under Bank Act:
- Are merchant balances repayable?
- Are reserves accessible?
- Is there liquidity mismatch?
- Is there implicit repayment obligation?

Deposit ambiguity -> mandatory escalation.

**Layer D — Rail & Settlement Classification**
Under Canadian Payments Act ecosystem:
- Direct clearer?
- Indirect clearer?
- Sponsored participant?
- Who controls final settlement?

Liability chain must be mapped.

## 3. Structural Phases

**Phase I — Perimeter Stabilization**
- MSB determination
- RPAA classification
- Deposit screening

**Phase II — Funds Flow Hardening**
- Settlement timing validation
- Reserve isolation review
- Insolvency stress test

**Phase III — Governance Integration**
- AML recalibration
- Safeguarding documentation
- Board reporting structure
