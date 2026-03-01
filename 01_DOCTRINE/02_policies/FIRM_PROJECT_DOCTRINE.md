---
id: 01_doctrine__02_policies__firm_project_doctrine_md
title: Firm Project Doctrine
owner: ML1
status: draft
version: 1.0
created_date: 2026-02-26
last_updated: 2026-02-26
tags: []
---

# Firm Project Doctrine

**Domain:** 02_Levine_Law_Portfolio → 03_FIRM_OPERATIONS  
**Authority:** ML1  
**Version:** Draft v1.0

---

## I. What Qualifies as a Firm Project

A Firm Project is any time-bound effort that:
- Changes firm capability, structure, economics, governance, or risk posture.
- Introduces new tools, roles, workflows, or control mechanisms.
- Modifies or creates doctrine within any portfolio domain.
- Requires cross-domain coordination.
- Requires measurable success criteria.

The following do not qualify as Firm Projects:
- Routine operational execution within approved doctrine.
- Maintenance activities that do not alter structure or authority.
- Matter-specific work.
- Minor configuration adjustments with no structural impact.

If classification is uncertain, default to Project status.
No structural change occurs outside a formal project container.

---

## II. Stage Model (Mandatory)

All Firm Projects must pass through five stages.
No stage may be skipped.

### Stage 1 — Initiation
**Purpose:** Establish justification and authority.

**Required Artifacts**
- PROJECT_CHARTER.md
- PROBLEM_STATEMENT.md
- SUCCESS_CRITERIA.md
- STAKEHOLDERS.md
- RISKS_INITIAL.md
- APPROVAL_RECORD.md

**Gate to Stage 2**
- Explicit ML1 approval of Project Charter.
- No Planning begins without approval.

---

### Stage 2 — Planning
**Purpose:** Define scope, execution design, and measurement architecture.

**Required Planning Artifacts**
- SCOPE_DEFINITION.md
- WORKPLAN.md
- MILESTONES.md
- RESOURCE_PLAN.md
- ASSUMPTIONS_CONSTRAINTS.md
- DEPENDENCIES.md
- RISK_REGISTER.md
- COMMUNICATION_PLAN.md

**Mandatory Measurement Architecture**
The following standalone artifacts are required for all projects:
- METRIC_DEFINITION.md
- MEASUREMENT_METHOD.md
- BASELINE_CAPTURE_PERIOD.md
- VALIDATION_REVIEW.md
- ML1_METRIC_APPROVAL.md

**Measurement Requirements**
- Metrics must be operationalizable.
- Measurement method must be documented and auditable.
- A baseline capture period is required prior to structural change.
- Validation review must analyze captured data.
- No Implementation begins without explicit ML1 Metric Approval.

**Gate to Stage 3**
- ML1 approval of Scope.
- ML1 approval of Metrics.
- No implementation proceeds without both approvals.

---

### Stage 3 — Implementation
**Purpose:** Execute approved scope under defined controls.

**Required Artifacts**
- EXECUTION_LOG.md
- DECISION_LOG.md
- CHANGE_LOG.md
- ISSUE_LOG.md
- DELIVERABLES_TRACKER.md
- QA_CHECKLIST.md

**Change Control**
- All scope deviations require entry in CHANGE_LOG.md.
- Material changes require explicit ML1 approval.
- Implementation may not alter metrics without re-entering Planning.

---

### Stage 4 — Monitoring
**Purpose:** Measure performance against approved metrics.

**Required Artifacts**
- STATUS_REPORT.md
- KPI_DASHBOARD.md
- VARIANCE_REPORT.md
- RISK_UPDATES.md
- STAKEHOLDER_UPDATES.md

Metrics may not be modified without documented review and ML1 approval.

---

### Stage 5 — Closing
**Purpose:** Formalize outcome and determine disposition.

**Required Artifacts**
- DELIVERABLE_ACCEPTANCE.md
- LESSONS_LEARNED.md
- POST_IMPLEMENTATION_REVIEW.md
- FINAL_STATUS_REPORT.md
- ARCHIVE_INDEX.md

**Required Disposition**
Project must be declared as one of:
- Completed
- Promoted
- Paused
- Killed

No project may end without formal Closing documentation.

---

## III. Approval Authority Rules

- ML1 is the sole binding authority.
- ML2 records, structures, and preserves — it does not authorize.
- Draft artifacts are non-binding.
- No stage advancement occurs without explicit ML1 approval.
- Silence does not constitute approval.
- Promotion of outputs into doctrine requires written approval record.

---

## IV. Cross-Project Dependency Handling

- All dependencies must be declared during Planning.
- Upstream constraints override downstream scheduling.
- Governance-layer projects may function as gating constraints.
- Capacity constraints must be measured before expansion projects proceed.
- If a dependency risk becomes material, the affected project pauses pending resolution.
- No project may assume supervision, delegation capacity, or execution bandwidth without validated measurement.

---

## V. Promotion and Migration Rules

Strategic Projects are non-authoritative containers.
Outputs become doctrine only upon formal promotion.

**Promotion Requirements**
- Completion of Closing stage.
- Explicit ML1 approval.
- Migration record specifying:
  - Destination domain.
  - Version number.
  - Effective date.
  - Impacted artifacts.

After promotion:
- Project remains historical.
- Doctrine becomes authoritative.
- Strategic container does not retain governing authority.

No doctrine originates inside a Strategic Project without migration.

---

## VI. Termination Criteria

A project may be terminated if:
- Strategic rationale no longer applies.
- Metrics fail validation.
- Capacity constraints prevent safe execution.
- Risk exceeds acceptable threshold.
- ML1 withdraws authorization.

**Termination Requirements**
- Written explanation.
- Lessons Learned artifact.
- Archive index.
- Clear statement of residual obligations.

Killed projects remain permanently archived.

---

## VII. Documentation Permanence Rules

- All project artifacts are durable records.
- No deletion of project history.
- Revisions require version tracking.
- Baseline data may not be overwritten.
- Metric evolution must preserve prior definitions.
- Archived projects remain searchable and reconstructible.
- Strategic change must remain auditable.
