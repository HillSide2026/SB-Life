---
id: 02_playbooks__corporate__decision_lenses__dl_tax_01_tax_structure_considerations_md
title: Decision Lens: DL-TAX-01 Tax Structure Considerations
owner: ML1
status: draft
created_date: 2026-02-28
last_updated: 2026-02-28
tags: []
---

# Decision Lens: DL-TAX-01 Tax Structure Considerations

## When to Use

Transaction design may be materially affected by tax structuring dependencies.

## Decision Factors

| Factor | Considerations |
|--------|----------------|
| Tax dependency | Is transaction validity contingent on tax assumptions? |
| Election requirements | Are time-sensitive elections required? |
| Structure alternatives | Do alternatives change tax posture materially? |
| Documentation burden | Can documentation support intended tax treatment? |

## Default Recommendation Logic

Flag and isolate tax-dependent branches; avoid implicit tax assumptions.

## Escalation Hooks

Escalate whenever legal path selection relies on unresolved tax advice.
