---
id: AEG-SPEC-07
title: Memory System
prefix: MEM
version: 1.0.0
status: Active
part-of: AEG-RS
last-updated: 2026-07-05
---

# Subsystem 07 — Memory System

## Purpose

A stateless workforce (INV-2) needs an institutional memory that is *curated* — because a
memory that accepts everything becomes a landfill that poisons retrieval. This subsystem
defines what the organization remembers, who may write it, how contradictions resolve,
and how memory feeds back into work (via CTX).

## 1. Typed Stores (under `memory/`)

| Store | Contains | Prime consumer |
|---|---|---|
| `decisions/` | ADRs — platform and per-pack pointers | everyone (via CTX) |
| `problems/` | Known-issues ledger: symptom, scope, workaround, owner | planners, reviewers |
| `rejected/` | Rejected ideas **with why** — prevents re-litigation | ANA (dedup), councils |
| `experiments/` | Hypothesis → method → result → verdict | research intents |
| `research/` | Distilled external research w/ provenance & trust level | domain skills |
| `lessons/` | Escape-analysis distillates: "this class of defect happens when…" | reviewers, QAE authors |
| `roadmap/` | Future intents with triggers ("build X when Y") | ANA priority, owner |
| `reviews/` | Per-module finding digests: what usually breaks here | REV assignment & briefing |
| `index/` | Generated retrieval indexes (doc-index, memory-index) | CTX |

## 2. Write Discipline

- **MEM-01 (MUST)** Memory writes happen only at gates: artifacts of types {ADR, council
  memo, escape analysis, experiment record, QA/review digest, task closure} auto-index;
  ad-hoc "lessons" enter as **memory proposals** requiring curator approval (Director or
  auditor). Chat is never memory (INV-2's converse: what should persist, persists formally).
- **MEM-02 (MUST)** Every entry carries: provenance (task id, authors), confidence,
  scope (platform / pack / module), expiry-review date. Unscoped or unattributed memory
  is invalid.
- **MEM-03 (MUST)** Contradiction check on write: new entries are matched against
  existing (same scope/topic); conflicts open a reconciliation micro-task — memory never
  holds two contradicting truths silently. The loser moves to `rejected/` with the
  supersession noted.
- **MEM-04 (MUST)** Deduplication & consolidation cadence: quarterly curation pass
  (merge near-duplicates, expire stale entries, promote recurring lessons into actual
  rules/checkers — a lesson cited 3× becomes a rule proposal, INV-9's ratchet).
- **MEM-05 (MUST)** Memory never duplicates governed documents — it *points* (doc id +
  section). Duplication forks truth (single-source law, INV-3).

## 3. Retrieval Discipline

- **MEM-06 (MUST)** Memory is indexed by: domains, module/path globs, rule-ids cited,
  artifact types. CTX queries top-k per store class with per-store caps (lessons crowd
  out decisions if unmanaged).
- **MEM-07 (MUST)** Retrieved memory arrives in bundles marked with confidence + age;
  workers MUST treat low-confidence/old entries as leads to verify, not facts
  (`verify-before-relying` is part of the mandatory quick-card).
- **MEM-08 (MUST)** `rejected/` is consulted by ANA at intake: a task re-proposing a
  rejected idea gets the rejection attached to its profile — re-litigation requires new
  evidence, not amnesia.
- **MEM-09 (SHOULD)** Review briefings auto-include the touched modules' `reviews/`
  digests — reviewers start where past defects cluster (highest-yield attention).

## 4. Memory Health

- **MEM-10 (MUST)** Health metrics (TEL): retrieval hit-rate (memory items cited in
  outputs), contradiction backlog, expired-unreviewed count. A store whose entries are
  never cited shrinks (collect less); a backlog of contradictions blocks new writes to
  that topic until reconciled.
- **MEM-11 (MUST)** Memory is repository content: versioned, reviewable, diffable.
  Private/human-sensitive notes (TEL-02) live outside worker-visible stores.
