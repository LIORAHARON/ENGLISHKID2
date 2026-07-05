---
id: DOC-QS
title: Quality Standards
version: 1.0.0
status: Active
authority: L2
owner: Technical Director
last-updated: 2026-07-05
---

# Quality Standards

## Why this document exists

"Done" and "good" must be booleans, or they will be moods. This document defines the
measurable criteria behind every gate in the workflow (DOC-FLOW) and the checklists the
rulebook points at. If a criterion here can be argued about at gate time, the criterion is
defective — file an amendment, don't argue.

## 1. The Standard, in one sentence

**Every output must be: correct (verified), safe (guardian-clean), teachable (pedagogy
holds), usable by a non-reading child alone, within all budgets, accessible, documented,
and reversible.**

## 2. Gate Criteria (G0–G7)

### G0 — Idea admitted
- [ ] Feature Brief complete (all template sections non-empty, learner outcome first)
- [ ] No constitutional invariant conflict (guardian scan recorded)
- [ ] Scored and ordered vs backlog

### G1 — Design approved
- [ ] Learning objective maps to specific mastery states (or SPEC-CURRICULUM delta filed)
- [ ] UX flow covers: instruction, action, feedback, scaffold ladder (3 levels), idle path,
      exit/home, interruption resume — for **every** screen
- [ ] Every spoken line drafted; zero child-facing text-only information
- [ ] Choice count, target sizes, gesture vocabulary within A11Y-001…005 *on the design*
- [ ] Education + ux-child + guardian + feasibility reviews recorded with named reviewers
- [ ] Telemetry events registered (DATA-002) or explicitly "none"
- [ ] Asset & VO list with byte-budget estimate vs DOC-PS §5 headroom

### G2 — Ready to build (DoR)
- [ ] DOR-001…004 all pass (task class recorded, acceptance criteria testable)
- [ ] Contract changes identified; ADR drafted for each breaking change
- [ ] Work sliced into PRs ≤ 400 LoC (GIT-006); order defined
- [ ] Performance forecast names touched budgets + expected direction

### G3 — Implementation honest-green
- [ ] CI fully green on every slice (GIT-009); zero warnings (CODE-006)
- [ ] Coverage floors held: core ≥ 90/85, services ≥ 80/75, overall ≥ 70 (TEST-002)
- [ ] New failure points each mapped to an ERR-002 tier (list in PR)
- [ ] No orphan TODOs (CODE-012), no dead code (CODE-020), no unregistered
      events/assets/strings (registries diff clean)
- [ ] Plan updated to match reality (deviations documented)

### G4 — Optimized & accessible
- [ ] PERF-002 before/after table present; all touched DOC-PS budgets green **on Tier C**
- [ ] No regression > 10% on any budget metric (PERF-003)
- [ ] Mini-soak on touched scenes: zero listener/texture growth on revisit (MEM-010)
- [ ] A11Y feature checklist: targets ≥ 88 px, spacing ≥ 24 px, contrast ≥ 4.5:1/3:1,
      color-independent signals, reduced-motion variant, audio-off completability,
      replay affordance, no forbidden gestures — each verified, not assumed
- [ ] Bundle/asset diff within budget; asset registry diff reviewed (ASSET-020)

### G5 — Self-review complete
- [ ] REV-001…005 evidence in PR (cold pass stated, adversarial findings listed,
      confession non-empty, run-proof attached, rules cited)
- [ ] Child-facing content: human sign-off recorded (Invariant 8) — **AI cannot self-pass this line**
- [ ] Privacy delta checklist if any data surface moved (PRIV-007): fields enumerated,
      purpose stated, retention class assigned, guardian sign-off

### G6 — QA verified
- [ ] Class matrix executed: XS/S = targeted regression; M = Tier A+C, offline, audio-off,
      interruption; L/XL = full matrix incl. all tiers, pseudo-locale build (L10N-008),
      parent-gate probing, moderated child playtest (TEST-020) with findings triaged
- [ ] Zero P0/P1 open; P2/P3 accepted by owner with expiry dates
- [ ] Regression suite green; visual regression diffs approved (TEST-012)
- [ ] QA Report artifact complete

### G7 — Release
- [ ] Staging = production artifact (REL-002); staging full-pass
- [ ] 30-min scripted soak green (MEM-010): heap growth < 10%, zero scene-revisit growth
- [ ] Crash-free sessions on staging watch ≥ 99.5%; production watch window armed with
      REL-005 triggers and a named rollback owner
- [ ] Both changelogs written (REL-007); Release Record drafted
- [ ] Privacy policy still matches actual behavior (PRIV-009)

## 3. Standing Quality Metrics (product-level, reviewed weekly)

| Metric | Target | Floor (action trigger) |
|---|---|---|
| Crash-free sessions | ≥ 99.8% | < 99.5% → rollback/hotfix |
| Save-data loss events | 0 | any → P0 |
| Child-stuck signals (rage-tap clusters, idle-abandon at same node) | trending down | node > 2σ → design ticket |
| First-run completion (setup → first celebration) | ≥ 90% | < 80% → funnel investigation |
| VO coverage per enabled locale | 100% | any gap → release-blocking (TEST-008) |
| Open overdue debt | 0 items | DEBT-005 ceilings → feature freeze |

## 4. Zero-Defect Classes (block at every gate, every class, including hotfixes)

1. Crash, hang, or frozen input in the child surface
2. Child progress loss or save corruption
3. Wrong educational content (wrong letter, wrong sound, wrong association)
4. Privacy/data leak of any size; unregistered network endpoint
5. Child-reachable exit to external content without parent gate
6. Missing/broken audio instruction on any reachable path
7. Error text, developer UI, or broken layout visible to the child
8. Purchase/settings surface reachable without parent gate

## 5. Craft Bar (the subjective floor, made checkable)

For every child-facing change, the reviewer answers **yes** to all:
- Would a flagship children's studio ship this exact screen/interaction? (VIS-3)
- Does every tap respond within 100 ms with sound + motion? (UXP-3)
- Is there exactly one thing to do, and is it obvious to a pre-reader? (EDU-7)
- Did the reviewer *play it* — not just read it? (REV-004)

A "no" anywhere = not done, regardless of green gates. Record the "no" reason; three
same-themed "no"s = amendment proposal (the bar becomes a rule).
