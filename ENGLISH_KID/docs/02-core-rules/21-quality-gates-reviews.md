---
id: DOC-CR-21
title: Quality Gates, Reviews, DoR & DoD
version: 1.0.0
status: Active
authority: L1
prefixes: [DOR, DOD, REV, GATE]
last-updated: 2026-07-05
---

# Chapter 21 — Quality Gates, Reviews, Definition of Ready & Done

## Why this chapter exists

Quality is enforced at gates, not wished for at the end. This chapter defines the
*procedural* side — when work may start, when it may merge, how reviews are conducted —
while the measurable thresholds live in DOC-QS. Together they make "done" a boolean.

## 1. Definition of Ready (DOR) — work may start only when:

- **DOR-001 (MUST)** The task has a written goal traceable to a Constitution clause or an
  approved Feature Brief (DOC-FLOW §Idea/Design), and a task class (XS–XL).
- **DOR-002 (MUST)** For class M+: approved design artifacts exist (GDD-lite, UX flow,
  audio script list), the educational-review sign-off is recorded, and telemetry events
  are pre-registered (DATA-002).
- **DOR-003 (MUST)** Acceptance criteria are written and testable; performance budget
  deltas are forecast (which budgets this touches, expected direction).
- **DOR-004 (MUST)** Dependencies (assets, VO lines, content schemas, ADRs) are identified
  and either available or scheduled — a task blocked mid-flight on a knowable dependency
  is a planning defect.

## 2. Definition of Done (DOD) — work is done only when ALL hold:

- **DOD-001 (MUST)** Acceptance criteria demonstrably met (evidence in PR: test names,
  screenshots/recordings for visual work).
- **DOD-002 (MUST)** All CI gates green (GIT-009), coverage floors held (TEST-002),
  zero new warnings.
- **DOD-003 (MUST)** Applicable checklists passed: A11Y (A11Y-017), privacy delta
  (PRIV-007), budget deltas recorded (PERF-002) and within DOC-PS.
- **DOD-004 (MUST)** Documentation updated in-PR (DOCS-001); registries updated; debt
  logged for any accepted shortcut (DEBT-001).
- **DOD-005 (MUST)** Self-review completed and recorded (REV-001…005).
- **DOD-006 (MUST)** For child-facing changes: human review of content/UX per Invariant 8
  (AI self-approval is insufficient by constitution).
- **DOD-007 (MUST)** Works on the QA matrix subset for its class (DOC-QS §G6): at minimum
  one Tier C profile for anything touching the child surface.

## 3. Self-Review Protocol (REV) — mandatory for every PR

- **REV-001 (MUST)** Cold pass: re-read the entire diff top-to-bottom *after* a context
  break (or as a fresh AI pass with reviewer persona), before requesting review/merge.
- **REV-002 (MUST)** Adversarial pass: actively hunt — leaks (MEM checklist), failure
  paths (ERR-002 tier per new failure point), boundary validation (CODE-004), rule
  violations in the loaded chapters. Findings are *fixed or logged*, never silently known.
- **REV-003 (MUST)** The PR description includes a self-review confession section:
  what is least certain, what was hardest, which rules were closest to violated, what a
  hostile reviewer would attack. Empty confessions are gate failures — every diff has a
  weakest point. *Why:* honesty here is what makes solo/AI review work at all.
- **REV-004 (MUST)** Run-the-product proof: for any child-facing change, the author ran
  the affected flow and attests to it (recording/screenshot for visual changes).
- **REV-005 (MUST)** Rule citations: the self-review names the chapters loaded and the
  specific rules checked (AIC-3) — reviewable evidence that the rulebook was applied.

## 4. Review Semantics (for human or second-session review)

- **REV-006 (MUST)** Finding taxonomy: `blocker` (violates MUST/invariant/budget) —
  cannot merge; `major` (correctness/design risk) — fix or explicitly defer with debt
  entry; `minor`/`nit` — author's discretion, batched.
- **REV-007 (MUST)** Reviews critique the work, cite rules for blockers, and propose the
  fix direction — "I don't like it" is not a finding.
- **REV-008 (MUST)** Review scope honesty: a reviewer who skimmed states what was and
  wasn't reviewed; silent partial review is worse than declared partial review.

## 5. Gate Chain (GATE) — summary, thresholds in DOC-QS

- **GATE-001 (MUST)** The gate chain G0–G7 (DOC-QS §2) maps 1:1 to workflow stages
  (DOC-FLOW); no stage's output proceeds without its gate.
- **GATE-002 (MUST)** Gates fail loudly and specifically: a failed gate names the rule/
  threshold violated and the evidence — "doesn't feel ready" is not a gate result.
- **GATE-003 (MUST)** Gate results (pass/fail + evidence) are recorded in the task
  artifact trail (DOC-FLOW §5) — auditability of "how did this ship?" is a feature.
- **GATE-004 (MUST)** Zero-defect classes (DOC-QS §4) block at *every* gate regardless of
  task class or urgency — including hotfixes.
