---
id: AEG-SPEC-05
title: Skill Lifecycle
prefix: LCY
version: 1.0.0
status: Active
part-of: AEG-RS
last-updated: 2026-07-05
---

# Subsystem 05 — Skill Lifecycle

## Purpose

Skills are organizational capability, and capability must be grown, proven, maintained,
and retired deliberately. This subsystem defines the state machine every skill traverses
and the evidence required at each transition — so the skill portfolio stays trustworthy
as it scales past 100.

> **Public alias names** (used in skill-facing docs, defined in `skill-framework/04`):
> Draft = Draft · **Experimental = Trial** · **Production = Active** · Deprecated =
> Deprecated · Archived = Archived. The state machine below remains the single canonical
> definition; aliases never add states.

## 1. State Machine

```mermaid
stateDiagram-v2
    [*] --> Proposed: gap analysis filed
    Proposed --> Draft: Director grants domains (DIR rights table)
    Draft --> Trial: charter complete + registry CI green
    Trial --> Active: 2+ real tasks, outputs passed gates w/o skill-caused rework
    Trial --> Draft: trial failures → rework
    Active --> Paused: owner absent / compat pending / incident
    Paused --> Active: revalidated
    Active --> Deprecated: mandate absorbed / obsolete
    Deprecated --> Archived: ≤ 2 quarters, consumers migrated
    Archived --> [*]: tombstone remains in registry forever
```

## 2. Transition Rules

- **LCY-01 (MUST)** **Creation (→Proposed):** a one-page proposal: capability gap
  (with task evidence — which recent tasks lacked this expertise), requested owned
  domains, overlap analysis against the registry. No gap evidence, no skill — skills
  are pulled by demand, never pushed by enthusiasm.
- **LCY-02 (MUST)** **Activation (Trial→Active):** requires ≥2 real tasks where the
  skill led or consulted, zero skill-attributable gate failures, and telemetry
  initialized. Promotion is a Director decision recorded in the registry (DIR rights).
- **LCY-03 (MUST)** **Execution states (per worker instance):**
  `instantiated → briefed → working → blocked → done`. `blocked` requires a named
  blocker on the blackboard (COM) — silent stalls are watchdog events (DIR-12).
- **LCY-04 (MUST)** **Pause (skill-level):** paused skills stop receiving assignments;
  in-flight tasks complete on pinned versions (LDR-06). Pause reasons are registry-recorded.
- **LCY-05 (MUST)** **Resume:** requires revalidation against current AEGIS + pack
  versions (RS-02) — a skill paused across a platform major is effectively re-trialed.
- **LCY-06 (MUST)** **Checkpoint/handoff contract:** any `working` instance MUST be
  resumable by a different worker/model from artifacts + blackboard alone (INV-2).
  Concretely: work-in-progress is committed at stage boundaries with a `handoff-note`
  (state, next steps, open risks). The watchdog tests this brutally: reassignment IS the
  recovery mechanism.
- **LCY-07 (MUST)** **Upgrade:** semver — patch: clarifications; minor: added knowledge/
  checklists; major: mandate/ownership change (re-runs ownership uniqueness, REG-02).
  Major upgrades run **shadow mode** first: new version consults (non-binding) on ≥2
  tasks alongside the old; divergences reviewed before cutover.
- **LCY-08 (MUST)** **Deprecation:** consumers (activation routes, council seats,
  dependencies) migrate before Archived; registry tombstone preserves id, final version,
  domain history — citations never dangle.
- **LCY-09 (MUST)** **Telemetry-driven demotion:** escape-rate or rework-rate crossing
  thresholds (set in `registry/taxonomies/thresholds.yaml`) triggers: tightened review on
  that skill's outputs (one extra reviewer) → if persistent, forced Draft for charter
  surgery. Skills earn autonomy; they don't keep it for free (INV-9).
- **LCY-10 (MUST)** Every escape analysis names the skills in the lineage; the fix lands
  in the responsible skill's checklists (its L2), not just in project rules — skills
  learn the way the platform learns.
