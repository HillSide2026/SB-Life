---
id: 02_playbooks__corporate__playbook_status_gates_md
title: Corporate Playbook Status Gates
owner: ML1
status: draft
created_date: 2026-02-28
last_updated: 2026-02-28
tags: []
---

# Corporate Playbook Status Gates

## Purpose

Define explicit transition criteria for Corporate playbook artifacts using the canonical status lifecycle:

- `draft`
- `proposed`
- `approved`
- `deprecated`

Status values align with `00_SYSTEM/schemas/SCHEMAS.md`.

## Scope

Applies to:
- Corporate solution packets under `02_PLAYBOOKS/CORPORATE/SOLUTIONS/`
- Corporate strategy packets under `02_PLAYBOOKS/CORPORATE/STRATEGIES/`
- Corporate agent specs that directly govern solution selection/routing

## Status Definitions

### `draft`

Work in progress. Not execution-authoritative.

### `proposed`

Quality-complete and internally review-ready. Awaiting explicit ML1 decision.

### `approved`

ML1-approved and execution-authoritative for its declared scope.

### `deprecated`

Superseded. Retained for audit only; must point to replacement.

## Gate Criteria

## Gate: `draft` -> `proposed`

All criteria must pass.

### For Solutions

1. Packet completeness:
- `README.md`
- `SOLUTION_SCOPE.md`
- `SOLUTION_ASSEMBLY.md`
- `COMMON_ARTIFACTS.md`
- `RISK_PROFILE.md`

2. No unresolved placeholders:
- no `TBD`
- no "pending ML1 approval" inside operative sections

3. Execution determinism minimum:
- required inputs are explicit
- sequence is explicit
- escalation triggers are explicit
- required gates are explicit

4. Reference integrity:
- all linked adjacent solutions/strategies resolve
- referenced IDs/components exist or are explicitly marked non-blocking

5. QA evidence exists:
- a Tier review artifact exists under `04_INITIATIVES/LL_PORTFOLIO/07_STRATEGIC_PROJECTS/LLP-001_CORPORATE_ENTITY_MANAGEMENT/`

### For Strategies

1. Packet completeness:
- `STRATEGY_SCOPE.md`
- `STRATEGY_ARCHITECTURE.md`
- `COMPONENT_SOLUTIONS.md`
- `RISK_SURFACE.md`
- `VERSION.md`

2. No unresolved placeholders in core sections.
3. Component solutions are valid and currently registered.

## Gate: `proposed` -> `approved`

All criteria must pass.

1. ML1 approval artifact exists in `06_RUNS/approvals/` with:
- artifact(s) approved
- decision date
- approver
- constraints/conditions (if any)

2. Frontmatter updated:
- `status: approved`
- `last_updated` updated

3. Canonical references synchronized:
- solution/strategy registries
- agent approved-solutions tables
- collision and intake packs
- taxonomy map (`02_PLAYBOOKS/CORPORATE/CANONICAL_TAXONOMY.md`)

4. No conflicting artifact remains labeled `approved` for the same role/scope.

## Gate: `approved` -> `deprecated`

All criteria must pass.

1. Replacement path documented (if applicable).
2. `status: deprecated` set on deprecated artifact.
3. Links in registries and agent docs updated to replacement.
4. Approval/deprecation decision recorded in `06_RUNS/approvals/`.

## Gate Checklist Template

Use this checklist in review artifacts:

- Status transition requested: `draft -> proposed` | `proposed -> approved` | `approved -> deprecated`
- Packet completeness: PASS/FAIL
- Placeholder check: PASS/FAIL
- Determinism check: PASS/FAIL
- Reference integrity: PASS/FAIL
- QA evidence present: PASS/FAIL
- ML1 approval artifact present (if required): PASS/FAIL
- Final decision: HOLD | PROPOSE | APPROVE | DEPRECATE

## Decision Rule

If any required criterion fails, status does not advance.
