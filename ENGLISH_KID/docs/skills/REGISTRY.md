---
id: SKILL-REG
title: Skill Registry
version: 1.0.0
status: Active
authority: L4 registry (governed by DOC-SKILL)
owner: Technical Director
last-updated: 2026-07-05
---

# Skill Registry

## Why this document exists

DOC-SKILL §9 (SKL-023): this registry is the **only** source of truth for which skills
exist, in what state, owning which domains. A skill not listed here does not exist,
regardless of what files claim otherwise. Ownership uniqueness (every rule domain has
exactly one owner) is checked against this table at every registration and major bump.

## 1. Registered Skills

> **Current count: 0.** The OS is at Phase 0; skills are authored via the lifecycle in
> DOC-SKILL §10 (Proposed → Draft → Trial → Active). The planned initial set is listed in
> DOC-SKILL §3 — planning is not registration.

| Skill | Tier | Version | State | OS compat | Owned domains | Last validated |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — |

## 2. Domain Ownership Map (claims become exclusive on registration)

| Rule domain / spec | Owning skill (when registered) |
|---|---|
| *(populated at first registration; uniqueness enforced per SKL-005 item 3)* | |

## 3. Registration Protocol (summary — full text DOC-SKILL §10)

1. File a one-page proposal (gap, requested domains, overlap analysis) → TD approves grant (SKL-024).
2. Complete charter per SKL-005; enter `Draft`.
3. Run ≥ 2 real tasks in `Trial` with outputs double-checked at gates (SKL-025).
4. Promote to `Active`: add the row above, update the routing table in the orchestrator
   charter, record owned domains in §2 (SKL-026).
5. Deprecation/retirement leaves a tombstone row (state `Retired`, domains struck through)
   so historical citations never dangle (SKL-028).

## 4. Tombstones

*(none)*
