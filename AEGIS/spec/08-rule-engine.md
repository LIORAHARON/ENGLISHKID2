---
id: AEG-SPEC-08
title: Rule Engine
prefix: RUL
version: 1.0.0
status: Active
part-of: AEG-RS
last-updated: 2026-07-05
---

# Subsystem 08 — Rule Engine

## Purpose

Hundreds of rules across platform and packs are useless if every worker must "know" which
apply. The Rule Engine resolves, per task, the exact **Applicable Rule Set (ARS)** —
with inheritance, tightening overrides, and waivers — so downstream stations (workers,
QAE, REV) operate against one explicit, citable law object.

## 1. Rule Sources & Precedence

```
1. AEGIS Platform Invariants (INV)            — absolute, never waivable
2. Mounted pack constitution (e.g., proj.english-kid L0)
3. Pack core rules (L1) and standards (L2)
4. AEGIS platform defaults (rules/platform/, rules/domains/)
5. Module-level rules (pack-internal, tightening only)
6. Task-level instructions
```

- **RUL-01 (MUST)** Precedence is top-wins; lower layers may **tighten only** (INV-6).
  A pack rule contradicting (loosening) a platform invariant is invalid at mount time.
- **RUL-02 (MUST)** Platform defaults apply where a pack is silent — a young project
  inherits mature engineering law for free; a mature pack (like `proj.english-kid`)
  shadows most defaults with its own stricter chapters.

## 2. Machine-Readable Rule Metadata

- **RUL-03 (MUST)** Every rule carries (in chapter front-matter or a rules manifest):
  `id`, `weight` (MUST/SHOULD/MAY), `selectors` (domains, path-globs, artifact-types,
  intents, risk-flags), `checkable` (auto / assisted / manual), `checker-ref` (QAE tool
  id when auto), `owner-skill`. Prose rules without metadata don't resolve — they decay
  into folklore (INV-3).

## 3. Resolution → the ARS

- **RUL-04 (MUST)** Resolution inputs: Task Profile (domains, intent, risk flags,
  deliverable types) + touched-path forecast (from PLN impact map when available).
  Output: the **ARS** — a committed task artifact listing every applicable rule id,
  weight, source layer, and checkability.
- **RUL-05 (MUST)** The ARS has two layers itself (CTX-01 applies): a summary (chapter
  list + MUST-count + notable tightenings) for every bundle, and the full set for the
  lead worker and QAE.
- **RUL-06 (MUST)** Static conflict detection runs in CI over the whole rulebase
  (contradictory selectors + opposing weights); dynamic conflicts at resolve time settle
  by precedence, else escalate per DIR-13. Every dynamic conflict files a rule-gap
  proposal (DIR-14).
- **RUL-07 (MUST)** ARS is recomputed when scope changes (replanning, new touched paths)
  — a mid-task domain discovery (e.g., code suddenly touches privacy surface) MUST
  re-resolve, potentially raising R-level (ANA-05 re-runs).

## 4. Overrides & Waivers

- **RUL-08 (MUST)** Waivers: MUST-rules only, necessity demonstrated, time-boxed
  (≤ 90 days), logged to the pack's debt ledger, approved per DIR rights table
  (council for MUST-waivers). INV and pack-constitutional rules are never waivable.
- **RUL-09 (MUST)** Project-specific rules: packs register chapters with the same
  metadata schema; mount-time validation checks selector syntax, id uniqueness within
  the namespace, and tighten-only compliance against platform defaults.
- **RUL-10 (MUST)** Rule lifecycle mirrors skills: rules cite owners; rules whose owner
  skill retires transfer ownership before the skill archives (LCY-08); rules uncited by
  any ARS for two quarters are retirement candidates at the retrospective (RS-04).

## 5. Enforcement Wiring

- **RUL-11 (MUST)** The ARS is the shared contract: workers cite rule ids from it
  (uncited compliance claims are unverifiable); QAE runs exactly the `checkable: auto`
  subset (QAE-02); REV checklists derive from the `manual` subset; the approval record
  attests the full set. One law object, four consumers, zero drift.
- **RUL-12 (SHOULD)** Checkable-coverage ratio (auto-checkable ÷ total MUST rules) is a
  standing platform KPI — every quarter should convert more manual rules into checkers
  (INV-9: learning becomes tooling).
