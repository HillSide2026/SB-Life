---
id: llm_001_sys_001_decision_memo
title: SYS-001 Decision Memo — Agent Runtime Choice
owner: ML1
status: draft
created_date: 2026-02-26
last_updated: 2026-02-26
tags: [llm, run, strategic-diagnostic]
---

# Strategic Diagnostic — Requires ML1 Judgment

## Decision Required
Select the **agent runtime** for ML2 execution (SYS‑001):
- Claude Code agents
- MCP servers + orchestrator
- Custom SDK

This decision gates: SYS‑002/003/004 and SMA‑001..SMA‑005 deployment.

## Decision (Recorded)
- **Selected:** Option A — Claude Code agents
- **Decision owner:** ML1
- **Date:** 2026-02-26

## Decision Criteria (Minimum)
1. **Governance fit:** Enforces approval modes (Auto/Propose/Manual) and audit trails.
2. **Integration path:** Clean path to Gmail/SharePoint/Calendar read-only operations.
3. **Safety constraints:** Hard block on autonomous send/publish/invite.
4. **Implementation effort:** Time to first reliable run.
5. **Operability:** Ease of routine runs, logs, and run artifacts in `06_RUNS/`.

## Option A — Claude Code Agents (Current)
**Strengths**
- Already in use for system management sweeps and file operations.
- Lowest friction to continue ML2 work.
- Compatible with existing run artifacts under `06_RUNS/`.

**Constraints / Risks**
- Requires external integration bridging for Gmail/SharePoint/Calendar.
- More manual coordination for cross‑tool orchestration unless MCP layer added.

## Option B — MCP Servers + Orchestrator
**Strengths**
- Clean tool boundaries and capability‑level enforcement.
- Aligns with newly codified MCP policy pack (doctrine + schemas + run templates).
- Better auditability and explicit approval modes.

**Constraints / Risks**
- Higher initial setup complexity.
- Requires strict allowlists, token handling, and orchestration runner.

## Option C — Custom SDK
**Strengths**
- Full control of execution, schemas, and guardrails.
- Can hard‑wire governance into code paths.

**Constraints / Risks**
- Highest engineering cost.
- Longer time to first operational run.
- Potentially over‑engineered for Stage 2.

## Dependency Impact
- **SYS‑002/003/004** should not begin until SYS‑001 is decided.
- **SMA‑001..SMA‑005** deployment sequencing should follow runtime selection.

## Minimal Next Steps (If ML1 Approves)
1. Select runtime option (A/B/C) and declare as system default.
2. Define a single pilot use case (Gmail read-only or Calendar prep packet).
3. Set pass/fail criteria (audit artifacts + no‑send compliance).
4. Schedule a one‑week validation run and capture logs to `06_RUNS/`.

## Recommendation (Draft Only)
If speed and alignment with current operations are primary, Option A is fastest.
If formal tool governance and auditability are primary, Option B is structurally cleaner.
Option C is only justified if long‑term engineering control outweighs speed.

---

**Decision Owner:** ML1
