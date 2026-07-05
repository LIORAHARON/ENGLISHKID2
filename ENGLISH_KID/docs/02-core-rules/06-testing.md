---
id: DOC-CR-06
title: Testing Rules
version: 1.0.0
status: Active
authority: L1
prefixes: [TEST]
last-updated: 2026-07-05
---

# Chapter 06 — Testing

## Why this chapter exists

Tests are what let a stateless workforce (AI sessions) change code fearlessly: they are
executable memory. For this product they also guard something unusual — *pedagogy*: the
mastery model and adaptivity engine must behave exactly as designed, because a silent
logic bug here miseducates children invisibly.

## 1. Strategy & Coverage

- **TEST-001 (MUST)** Test pyramid: many unit tests (core, services), targeted integration
  tests (bridge, storage, module contract), few e2e flows (Playwright), plus specialized
  suites below.
- **TEST-002 (MUST)** Coverage floors (line/branch), enforced in CI:
  `core/` ≥ 90/85 · `services/` ≥ 80/75 · `bridge/` ≥ 80 · overall ≥ 70.
  *Why the asymmetry:* the core is pure and cheap to test and is where a bug damages
  learning; engine-side code is covered by smoke + e2e instead of brittle unit mocks.
- **TEST-003 (MUST)** Every bug fix ships with a regression test that fails before the
  fix. No test, no fix.
- **TEST-004 (MUST)** The mastery/adaptivity engine has scenario tests reading like
  pedagogy specs: simulated child sessions (sequences of attempts) asserting progression,
  regression handling, and spaced-repetition scheduling.

## 2. Determinism

- **TEST-005 (MUST)** Tests are deterministic: injected `clock` and seeded `rng`
  (CODE-016), fake timers, no real network, no reliance on execution order.
- **TEST-006 (MUST)** A flaky test is quarantined within 24h with a `DEBT` entry (P1) and
  fixed or deleted within 7 days. Retry-until-green is forbidden as a policy.

## 3. Specialized Mandatory Suites

- **TEST-007 (MUST)** **Content validation suite:** every content pack is schema-validated
  in CI; every referenced asset path, VO key, letter ID, and mini-game ID must resolve
  against registries. *Why:* content arrives in volume, partly AI-generated — the suite is
  the immune system.
- **TEST-008 (MUST)** **Audio completeness suite:** for every locale, every registered
  instruction/feedback key resolves to an existing audio file with duration > 0 (UXP-1 —
  a missing VO line is a blocking defect, not a polish item).
- **TEST-009 (MUST)** **Failure-path suite:** asset-load failure, storage-write failure,
  save corruption, and offline start are simulated and must land in the correct ERR-002 tier.
- **TEST-010 (MUST)** **Scene smoke suite:** every scene boots headless (create →
  update × N frames → shutdown) without errors and without leaking (MEM-004 hooks assert
  listener/texture cleanup).
- **TEST-011 (MUST)** **Save migration suite:** every save-schema version in history has a
  fixture; migrations run the full chain fixture → current and assert zero data loss.
- **TEST-012 (SHOULD)** **Visual regression:** key screens (home, one per mini-game,
  parent area) are screenshot-compared per PR that touches rendering/UI; diffs require
  explicit approval.
- **TEST-013 (MUST)** **e2e critical paths:** first-run (setup → first activity → first
  celebration), resume-after-kill, parent-gate correctness (child-plausible inputs fail,
  adult path succeeds), offline relaunch.

## 4. Test Quality

- **TEST-014 (MUST)** Test names state behavior: `advances letter to 'names' state after
  three correct namings across two sessions` — not `test mastery 3`.
- **TEST-015 (MUST)** One behavioral assertion cluster per test; setup goes into named
  builders/fixtures (`aChildProfile()`, `anAttempt(…)`), not copy-paste blocks.
- **TEST-016 (MUST NOT)** No snapshot tests for logic; snapshots are reserved for
  serialized schemas/registries where the diff *is* the review.
- **TEST-017 (MUST)** Tests never assert private internals; test through public APIs so
  refactors don't shred the suite.
- **TEST-018 (MUST)** CI wall-clock budget: unit+integration ≤ 5 min, full pipeline ≤ 10
  min. Exceeding it triggers test-architecture work (parallelization, sharding), not
  removal of tests.
- **TEST-019 (SHOULD)** Property-based tests for pure core algorithms (adaptivity bounds,
  scheduler invariants: "review gap never exceeds X", "difficulty never leaves [min,max]").

## 5. Human Play Testing (process pointer)

- **TEST-020 (MUST)** Automated tests cannot judge whether a 4-year-old understands.
  Every new mini-game requires a moderated child playtest before GA (protocol defined in
  DOC-FLOW §QA); findings feed the design stage, not just bug lists.
