---
id: 04_initiatives__system_portfolio__backlog_md
title: System Portfolio Backlog
owner: ML1
status: draft
created_date: 2026-02-08
last_updated: 2026-02-26
tags: []
---

# System Portfolio Backlog

## Purpose
Centralized backlog for System Portfolio initiatives. Items here are candidates for
inclusion in active roadmaps but do not authorize execution by themselves.

## Backlog Rules
- Items must include: description, owner (or TBD), and dependencies (if any)
- Items are prioritized by ML1; agents may propose but not reorder
- Promoted items move to active roadmap stages; completed items are removed or archived
- Backlog does not create doctrine or authorize execution

---

## Candidate Items

| ID | Description | Owner | Dependencies | Priority | Status |
|----|-------------|-------|--------------|----------|--------|
| SYS-004 | Set up Word/OneDrive read-only integration (document access) | Integration Steward | Stage 2 specs, SYS-001 | P1 | candidate |
| SYS-012 | Consolidate SMA-001..SMA-005 deployment into a single execution sequence (post SYS-001) | Portfolio Planning | SYS-001 | P1 | candidate |
| SYS-013 | Revisit MCP servers (if/when needed) | ML1 | TBD | P3 | candidate |
| SYS-010 | Execute first operating cycle (weekly cadence test) | All Agents | SMA-001 to SMA-005 | P2 | candidate |
| SYS-011 | Archive completed Stage 3 + Stage 4 artifacts | Knowledge Curation | Stage closures approved | P2 | candidate |

---

## Priority Legend
- **P0**: Blocking — must resolve before other work proceeds
- **P1**: High — core functionality, schedule ASAP
- **P2**: Medium — important but not blocking
- **P3**: Low — nice to have, schedule when capacity allows

---

## Recently Completed (for reference)
- **SYS-001**: Agent runtime choice — Claude Code agents — completed 2026-02-26
- **SYS-002**: Gmail read-only integration (OAuth app, scopes, audit logging) — completed 2026-02-26
- **SYS-003**: SharePoint read-only integration (Graph API, site scopes) — completed 2026-02-26
- **SMA-001..SMA-005**: System Management Agents deployment — completed 2026-02-26
- **Stage 1**: System Discovery & Readiness Baseline — archived
- **Stage 2**: Read-Only Integration Foundation — archived
- **Stage 3**: System-Level Agent Orchestration — READY_FOR_CLOSURE
- **Stage 4**: Portfolio Operating Rhythm — PAUSED (pending Stage 2/3 completion)

## How to Add Items
1. Add a row to the Candidate Items table
2. Assign an ID (sequential: SYS-001, SYS-002, etc.)
3. Leave Status as `candidate` until promoted to a roadmap stage
