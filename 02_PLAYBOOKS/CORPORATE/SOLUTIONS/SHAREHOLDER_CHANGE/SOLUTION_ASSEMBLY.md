---
id: 02_playbooks__corporate__solutions__shareholder_change__solution_assembly_md
title: Solution Assembly: Shareholder Change
owner: ML1
status: draft
created_date: 2026-02-08
last_updated: 2026-02-28
tags: []
---

# Solution Assembly: Shareholder Change

---

## Required Inputs

| Input | Notes |
|-------|-------|
| Transaction archetype | Transfer, issuance, redemption, or exchange/conversion (select one primary path) |
| Governing statute | OBCA or CBCA |
| Current cap table | Class-by-class holdings before change |
| Target cap table | Class-by-class holdings after change |
| Existing governance documents | Articles, by-laws, SA/USA, prior resolutions |
| Restriction and consent matrix | ROFR, pre-emptive rights, tag/drag, board/shareholder approvals |
| Counterparty profile | Existing vs new shareholder, related-party status |
| Consideration mechanics | Cash, property, services, debt set-off, and valuation basis |
| Timing and dependencies | Effective date, closing sequence, linked solution dependencies |
| Regulatory and tax flags | Securities exemption path and tax-election/rollover indicators |

---

## Deterministic Input Depth

| Depth | Minimum Dataset | Source |
|-------|-----------------|--------|
| D0 (classification) | Archetype, statute, and current/target cap tables | QB-SH-CHANGE-CORE (Q1-Q3) |
| D1 (constraints) | Existing document restrictions and authority chain | QB-SH-EXISTING + QB-CORP-AUTH |
| D2 (execution) | New shareholder onboarding facts, economics, securities/tax flags | QB-SH-NEW + DL-TAX-01 + RS-SEC-02 |

Rules:
- Do not assemble transaction documents until D1 is complete.
- Do not authorize closing until D2 is complete and required gates pass.

---

## Assembly Sequence

1. **Confirm eligibility** against Solution Scope and classify primary archetype.
2. **Collect D0 inputs** and freeze pre-change cap table baseline.
3. **Collect D1 inputs** and run restriction/consent analysis against governing documents.
4. **Collect D2 inputs** and activate securities/tax branches where triggered.
5. **Select branch package** (transfer, issuance, redemption, or exchange/conversion).
6. **Assemble transaction and governance artifacts** for the selected branch.
7. **Assemble records and filing artifacts** (register updates, certificates, statutory filings).
8. **Run gates and escalation routing** before execution authorization.

---

## Conditional Branches

| Archetype | Core Artifact Set | Mandatory Checks |
|-----------|-------------------|------------------|
| Transfer | Share transfer instrument/SPA, transfer resolutions, register/certificate updates | Transfer restrictions and consent mechanics satisfied |
| Issuance | Subscription docs, issuance resolutions, post-issuance cap table | Pre-emptive rights and pricing/consideration approvals satisfied |
| Redemption | Redemption docs, solvency and authorization resolutions, certificate cancellation | Solvency and statutory redemption conditions satisfied |
| Exchange/Conversion | Exchange/conversion docs, class-right alignment, amendment docs (if required) | Articles and class-right compatibility confirmed |

---

## Issue Maps

| ID | Name | Relevance |
|----|------|-----------|
| IM-SH-01 | Control & Voting | Governance implications of ownership shift |
| IM-SH-02 | Economic Rights | Distribution, participation, preferences |
| IM-SH-03 | Exit & Liquidity | Tag-along, drag-along, ROFR, put/call |
| IM-SH-04 | Transfer Restrictions | Consent requirements, pre-emptive rights |
| IM-CORP-01 | Corporate Formalities | Authorization, director duties |

---

## Decision Lenses

| ID | Name | Application |
|----|------|-------------|
| DL-GOV-02 | Control vs Economics | When voting and economic rights diverge |
| DL-RISK-01 | Minority Oppression Surface | Evaluating minority shareholder exposure |
| DL-TAX-01 | Tax Structure Considerations | When tax implications affect structure choice |
| DL-EXIT-01 | Exit Mechanism Selection | Comparing liquidity alternatives |

---

## Regulatory Surfaces

| ID | Name | Jurisdiction |
|----|------|--------------|
| RS-ON-01 | OBCA Filings | Ontario |
| RS-FED-01 | CBCA Filings | Federal (Canada) |
| RS-SEC-02 | Exempt Distribution Considerations | Securities (provincial) |
| RS-TAX-01 | Tax Election Filings | CRA |

---

## Question Banks

| ID | Name | Use Case |
|----|------|----------|
| QB-SH-CHANGE-CORE | Shareholder Change Core Questions | Initial scoping |
| QB-SH-EXISTING | Existing Shareholder Diligence | Understanding current state |
| QB-SH-NEW | New Shareholder Onboarding | Incoming shareholder qualification |
| QB-CORP-AUTH | Corporate Authorization Chain | Who approves what |

---

## Required Gates

| Gate | Purpose |
|------|---------|
| Intake completeness gate | D0-D2 inputs are complete and internally consistent |
| Document-constraint gate | Existing SA/USA/articles restrictions are mapped and addressed |
| Authorization gate | Board/shareholder approval chain is confirmed |
| Regulatory/tax gate | Securities and tax branches are resolved or escalated |
| QA consistency gate | Cap table, resolutions, and transaction docs reconcile |
| Escalation clearance gate | No unresolved mandatory escalation trigger remains |

---

## Escalation Routing

| Trigger Code | Trigger | Route | Blocker |
|--------------|---------|-------|---------|
| ESC-SHC-01 | Cap table ambiguity or conflicting records | ML1 review + records remediation | Yes |
| ESC-SHC-02 | SA/USA/articles conflict not resolvable mechanically | ML1 review; route to SHAREHOLDER_AGREEMENT update path if needed | Yes |
| ESC-SHC-03 | Dispute posture, oppression allegation, or litigation threat | Route to SHAREHOLDER_CONFLICT; add CRISIS_ADVISORY if urgent | Yes |
| ESC-SHC-04 | Change embedded in acquisition transaction | Route collision review to BUSINESS_ACQUISITION and sequence per matrix | Conditional (block if unresolved) |
| ESC-SHC-05 | Securities exemption uncertainty | Securities specialist referral + ML1 confirmation | Yes |
| ESC-SHC-06 | Tax-driven reorganization/rollover dependency | Tax specialist referral + ML1 decision | Yes |
| ESC-SHC-07 | Insolvency, regulator-facing, or reputational urgency | Immediate CRISIS_ADVISORY routing | Yes |

Routing rule:
- If a blocker trigger fires, pause assembly, record trigger code, route, and resume only after written resolution.

---

## Assembly Notes

- Not all components apply to every transaction
- Component selection is bounded by branch and gate logic
- Collision handling follows `../../AGENTS/SOLUTION_COLLISION_MATRIX.md`
