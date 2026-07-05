---
id: AEG-SPEC-04
title: Skill Loader
prefix: LDR
version: 1.0.0
status: Active
part-of: AEG-RS
last-updated: 2026-07-05
---

# Subsystem 04 — Skill Loader

## Purpose

Skills are knowledge, and knowledge costs context tokens (INV-7). The loader decides
*which* skills enter a worker's context, *how much* of each, *when* — so that a worker is
exactly as expert as the task requires and no fatter. The loader is to skills what the
Context Loader (CTX) is to documents; they share one context budget.

## 1. Loading Strategies

- **LDR-01 (MUST)** **Eager loading:** governance skills marked
  `mode: governance-always-on` (guardian, auditor) load L1 into every worker, always —
  safety presence is not optional (INV-1).
- **LDR-02 (MUST)** **Priority loading:** under budget pressure, load order is
  lead skill (full L2) → primary-domain consultants (L1+relevant L2 sections) →
  secondary consultants (L1 only) → nice-to-have (dropped, logged in the bundle manifest).
- **LDR-03 (MUST)** **Conditional loading:** activation triggers (REG `activation`)
  are evaluated against the Task Profile — domain confidences, risk flags, path globs.
  A skill activating outside its triggers is logged as a routing anomaly (TEL).
- **LDR-04 (MUST)** **Lazy loading:** a worker discovering mid-execution that it needs
  expertise it lacks requests it via the blackboard (`open-questions`, COM §3); the
  loader delivers the skill layer or spawns a consulting worker — the requesting worker
  never improvises outside its loaded competence (hallucination control).
- **LDR-05 (MUST)** **Dependency loading:** REG `dependencies` resolve topologically
  (cycles are a registry defect, REG-05); dependency L1s co-load with the dependent skill.

## 2. Skill Cache & Freshness

- **LDR-06 (MUST)** Within a task, loaded skill layers are cached per worker family and
  keyed by `skill-id@version`; a version bump mid-task does NOT hot-swap — the task
  finishes on its pinned versions (reproducibility, INV-4), and the pin is recorded in
  the bundle manifest.
- **LDR-07 (MUST)** Across tasks, the loader always resolves versions from the registry
  at task start — no stale skill knowledge rides along from previous tasks (INV-2).

## 3. Layered Skill Anatomy (what loading actually loads)

- **LDR-08 (MUST)** Every skill charter is authored in three layers with declared token
  footprints (REG `context-footprint`):
  - **L1 — Identity card (~100–150 tokens):** mandate, owned domains, non-goals,
    escalation triggers. Enough for other workers to know *when to summon it*.
  - **L2 — Working knowledge (≤ ~1,000):** procedures, checklists, contracts, key
    heuristics. What a lead needs to *do* the work.
  - **L3 — Deep knowledge (unbounded, sectioned):** patterns, pitfalls, worked examples,
    references — loaded by named section only, on demand (LDR-04).
- **LDR-09 (MUST)** A charter violating its declared footprints (>15% drift) fails
  registry CI — footprint honesty is what makes budget math work.

## 4. Lifecycle Hooks

- **LDR-10 (MUST)** On load, a skill's `input` contract is checked against the briefing
  (REG-03) — load fails loudly if unmet. On unload (task end), any skill-produced
  ephemeral notes either promote to artifacts/memory-proposals or die (COM §5) — the
  loader enforces that nothing survives informally (INV-2).
- **LDR-11 (SHOULD)** Load telemetry: which layers were loaded vs actually cited by
  outputs; chronically loaded-but-uncited skills get their triggers narrowed (INV-9 —
  the loader learns to stop over-inviting).

```mermaid
sequenceDiagram
    participant PLN as Planner
    participant LDR as Skill Loader
    participant REG as Registry
    participant W as Worker

    PLN->>LDR: load-set request (task profile, budget slice)
    LDR->>REG: resolve triggers, states, versions, deps
    REG-->>LDR: eligible skills + footprints
    LDR->>LDR: priority fit to budget (LDR-02)
    LDR->>W: briefing = L1s + lead L2 (+ pins)
    W->>LDR: lazy request (mid-task gap)
    LDR->>W: L3 section or consulting worker
    Note over LDR,W: all loads recorded in bundle manifest (INV-4)
```
