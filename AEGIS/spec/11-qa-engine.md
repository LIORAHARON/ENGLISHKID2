---
id: AEG-SPEC-11
title: QA Engine
prefix: QAE
version: 1.0.0
status: Active
part-of: AEG-RS
last-updated: 2026-07-05
---

# Subsystem 11 — QA Engine

## Purpose

Expensive attention (reviewers, councils, humans) must never be spent on problems a
machine can catch. The QA Engine is the automatic validation station that runs *before*
any review: rules, budgets, structure, naming, docs — mechanically, deterministically,
and fast. Its second mission is strategic: grow the fraction of law that is
machine-enforceable (RUL-12).

## 1. Checker Architecture

- **QAE-01 (MUST)** A **checker** is a registered tool (`tools/checkers/` +
  `registry/taxonomies/checkers.yaml`): id, checked rule ids, input types, runtime cost
  class, output schema (pass/fail + evidence + rule citation). Checkers are code and go
  through the pipeline like code (`meta` class).
- **QAE-02 (MUST)** The QA run for a task = exactly the checkers referenced by the ARS
  `checkable: auto` subset (RUL-11), plus the universal structural set (QAE-04). Nothing
  more (waste), nothing less (gap). The run manifest records checker versions (INV-4).
- **QAE-03 (MUST)** Ordering: cheap-first, fail-fast — schema/naming/structure before
  builds, builds before test suites, test suites before performance measurement.
  A failed cheap checker suppresses the expensive tail.

## 2. Universal Validations (every task, every pack)

- **QAE-04 (MUST)** The structural set:
  - **Rule validation:** ARS-auto subset green.
  - **Naming validation:** identifiers/files/events against pack naming chapters.
  - **Folder validation:** placements against pack DIR rules; no orphan/stray files.
  - **Architecture validation:** dependency direction, layer boundaries, import bans
    (boundary linting), registry reference integrity (no dangling ids).
  - **Documentation validation:** front-matter present, two-layer law (CTX-01),
    docs-with-code (changed behavior ⇒ changed docs), registry sync (assets/events/
    strings match code reality).
  - **Contract validation:** artifact schemas (REG output contracts), Task Profile
    completeness, plan-node exit artifacts present.
  - **Performance validation:** budget gates from the pack's ledger (bundle sizes,
    measurable thresholds) where CI-measurable; deeper measurement is a review-lens task.
- **QAE-05 (MUST)** QA verdicts are machine-readable and binary per checker; aggregate
  verdict `pass` is a precondition for entering REV — reviewers never see QA-failing
  work (attention protection).

## 3. Discipline

- **QAE-06 (MUST)** Checkers are deterministic: same input, same verdict. Flaky checkers
  are quarantined within 24h and fixed or retired — a lying gate is worse than no gate.
- **QAE-07 (MUST)** No worker may mark its own output QA-passed; QAE runs are
  runtime-executed, evidence-attached. Simulated/claimed QA results are a
  zero-tolerance governance defect.
- **QAE-08 (MUST)** Checker gaps discovered at review or escape (a manual finding that
  *could* have been automatic) file a checker-creation task — the ratchet that moves law
  from prose to machine (RUL-12, INV-9).
- **QAE-09 (SHOULD)** QA cost telemetry per checker (runtime, catch-rate); checkers that
  never fire in two quarters are audited for relevance (dead law detection).
