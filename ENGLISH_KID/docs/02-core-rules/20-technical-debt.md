---
id: DOC-CR-20
title: Technical Debt Rules
version: 1.0.0
status: Active
authority: L1
prefixes: [DEBT]
last-updated: 2026-07-05
---

# Chapter 20 — Technical Debt

## Why this chapter exists

Debt is not the enemy — *hidden* debt is (MAI-3). A studio shipping on a cadence takes
deliberate shortcuts; a professional studio prices them, logs them, and repays on
schedule. This chapter turns "we'll fix it later" from a lie into a contract.

## Rules

- **DEBT-001 (MUST)** The Debt Registry `DEBT.md` (created at first entry) is the single
  ledger. Entry fields: `DEBT-###`, date, class (see DEBT-002), description, why incurred,
  interest (what it costs while unpaid), repayment plan, due date, status.
- **DEBT-002 (MUST)** Debt classes: `waiver` (rule waived — CR-00 §3), `shortcut`
  (known-inferior implementation), `gap` (missing test/doc/tooling), `decay` (dependency
  rot, stale docs), `design` (architecture strain discovered under load).
- **DEBT-003 (MUST)** Every waiver auto-creates an entry with the waiver's expiry as due
  date (CR-00 §3); every `TODO`/`FIXME` cites an entry (CODE-012). Orphan debt markers
  fail CI (lint rule).
- **DEBT-004 (MUST)** Capacity contract: ~15% of each development cycle is reserved for
  debt repayment, oldest-due first. This allocation is skippable only by explicit owner
  decision, which itself gets logged as (meta-)debt.
- **DEBT-005 (MUST)** Debt ceilings (any breach freezes feature work until back under):
  > 10 open items overdue, or any item > 90 days overdue, or > 3 open `waiver`-class items
  touching the same module.
- **DEBT-006 (MUST)** Boy-scout scope: opportunistic cleanup is welcome *within the files
  a task already touches*; drive-by refactors beyond task scope are split into their own
  debt-repayment PR. *Why:* mixed PRs make both the feature and the cleanup unreviewable.
- **DEBT-007 (MUST)** Dependency hygiene cadence: security patches immediately (SEC-004);
  minors monthly (batched PR); majors quarterly evaluation with ADR per CODE-030.
  Skipped cycles are `decay` debt.
- **DEBT-008 (MUST)** Deprecation protocol for modules/APIs/content: mark deprecated (docs
  + lint warning) → migrate consumers → delete within 2 release trains. Nothing stays
  deprecated forever (CODE-020).
- **DEBT-009 (SHOULD)** Monthly debt review (DOC-FLOW §Maintenance): re-price interest,
  escalate items whose interest grew, close items made obsolete.
- **DEBT-010 (MUST)** Post-incident and escape-analysis actions (MAI-5) that are not
  fixed immediately enter the registry as `gap` debt with P1 due dates — incident lessons
  never live only in memory.
