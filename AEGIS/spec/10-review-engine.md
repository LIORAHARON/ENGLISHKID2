---
id: AEG-SPEC-10
title: Review Engine
prefix: REV
version: 1.0.0
status: Active
part-of: AEG-RS
last-updated: 2026-07-05
---

# Subsystem 10 — Review Engine

## Purpose

Review is the most expensive attention in the system — and the last line before defects
become escapes. The Review Engine decides *who* reviews, *how many*, *how deep*, and
*what approval means*, scaling all three with risk (INV-1) while enforcing independence
(INV-5).

## 1. Review Assignment (with DIR)

- **REV-01 (MUST)** Reviewer selection constraints, in force order: (1) not in the
  author lineage — no worker reviews output it produced, briefed, or planned; (2) model-
  family diversity per master §3 (R2+: at least one reviewer on a different model family
  than the author — decorrelates blind spots); (3) domain competence (REG capabilities);
  (4) affinity — past findings in the touched modules (MEM-09); (5) load balance.
- **REV-02 (MUST)** Review count: R0 = QAE only; R1 = 1 independent; R2 = 2 independent
  covering ≥2 lenses; R3 = council-grade (CNC) + mandated lenses + human. Extra reviewers
  are added per LCY-09 (skills under watch) and per zero-defect-class surfaces the pack
  declares.

## 2. Review Lenses (what §10 of the mission calls review types)

- **REV-03 (MUST)** Lenses are registered (taxonomy) and selected by CLS labels + risk
  flags; each lens has a charter checklist derived from the ARS `manual` subset (RUL-11):

| Lens | Triggered by | Owning skill class |
|---|---|---|
| Architecture | coupling ≥3, contract changes, `meta` | architecture skills |
| Performance | perf domain, budget-touching | performance skills |
| UX | ux/frontend/game domains | UX skills |
| Security | security flags, deps, endpoints | security skills + guardian |
| Educational | educational domain (pack-declared) | pack pedagogy skills |
| Accessibility | UI-touching tasks (pack-tightened) | a11y skills |
| QA/testing | always at R1+ | qa skills |
| Privacy/compliance | data flags | guardian (veto-holding) |

- **REV-04 (MUST)** Depth levels, chosen per lens per risk: `spot` (sampled diff),
  `standard` (full diff + checklist), `deep` (diff + re-derivation of key decisions),
  `adversarial` (active exploit/abuse attempt — mandatory for security lens at R2+).
  The assignment names the level; a reviewer who reviewed shallower than assigned has
  not reviewed (REV-08 honesty rule).

## 3. Findings & Verdicts

- **REV-05 (MUST)** Finding taxonomy: `blocker` (violates MUST/invariant/budget — cannot
  pass), `major` (correctness/design risk — fix or explicitly defer with debt entry),
  `minor`, `nit`. Findings cite rule ids from the ARS or state `judgment` explicitly —
  "I don't like it" is not a finding.
- **REV-06 (MUST)** Verdicts: `approve`, `approve-with-conditions` (conditions are
  machine-tracked, auto-reopen if unmet), `request-changes`, `reject-approach`
  (escalates to plan level, PLN-11). Reviewer disagreement (approve vs reject) resolves
  per DIR-13; two rounds unresolved → council.
- **REV-07 (MUST)** Final approval authority follows the master §3 table; the approval
  record lists: reviewers, lenses, depths, findings disposition, ARS attestation,
  `independence: full|degraded` (DM-02). Approval without this record is void (INV-4).

## 4. Review Quality Loop

- **REV-08 (MUST)** Reviews state their coverage honestly: what was reviewed, at what
  depth, what was skipped. Declared partial review is legitimate; silent partial review
  is a governance defect.
- **REV-09 (MUST)** Escaped defects debit the *approving* lineage: the lens that should
  have caught it gains a checklist item (LCY-10), and the reviewer-skill's scorecard
  records the escape (TEL-02). Review quality is measured by what gets past it, nothing else.
- **REV-10 (SHOULD)** Review briefings are pre-assembled by CTX: diff, ARS manual
  subset for the lens, module review digests (MEM-09), author's self-review confession.
  Reviewers spend attention on judgment, not on gathering.
