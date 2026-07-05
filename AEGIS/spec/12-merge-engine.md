---
id: AEG-SPEC-12
title: Merge Engine
prefix: MRG
version: 1.0.0
status: Active
part-of: AEG-RS
last-updated: 2026-07-05
---

# Subsystem 12 — Merge Engine

## Purpose

Parallel workers produce parallel truths. The Merge Engine turns N worker outputs into
one coherent changeset — resolving conflicts at the right altitude, catching duplicated
work, and normalizing style — so that gates and reviewers always evaluate a single,
unified reality (PLN-06).

## 1. Inputs & Preconditions

- **MRG-01 (MUST)** Merge inputs: the artifact set from fan-in nodes + the claims map
  (COM §4) + each artifact's provenance. Outputs lacking provenance or produced outside
  a claim are rejected pre-merge (they are protocol violations, not merge candidates).

## 2. Conflict Classes & Resolution Ladder

- **MRG-02 (MUST)** Conflicts are classified before resolution:
  - **Textual** — same file, disjoint intent (line-level collision).
  - **Semantic** — compatible text, incompatible behavior (both compile; together they
    break — e.g., two workers renamed the same concept differently).
  - **Decision-level** — outputs embody contradictory choices (two state-management
    approaches). This is not a merge problem; it is an unresolved decision that leaked
    past planning.
- **MRG-03 (MUST)** Resolution ladder: textual → auto three-way merge with
  claim-priority (the claim holder's version wins the overlap, the other rebases);
  semantic → the owning skill of the touched domain arbitrates (DIR-13 rung 2);
  decision-level → STOP, escalate to Director; if genuinely open, council. The Merge
  Engine never "picks" a decision-level winner silently — that would move a design
  decision into a diff.
- **MRG-04 (MUST)** Every non-trivial resolution is logged in the **merge report**:
  what conflicted, class, who arbitrated, what was dropped/rewritten. Dropped work
  retains provenance (the losing artifact archives with the task — INV-4, and its cost
  is reported honestly per PLN-05).

## 3. Duplicate & Waste Detection

- **MRG-05 (MUST)** Duplicate detection runs on every fan-in: same problem solved twice
  (similar diffs/artifacts) → keep by quality signals (QAE pre-pass, simplicity, budget
  spent), archive the loser, and file a telemetry event — duplication at merge means the
  *plan* failed to partition work (PLN feedback, INV-9).
- **MRG-06 (SHOULD)** Near-duplicate knowledge in documents (two artifacts explaining the
  same thing) merges into one + pointer, per the single-source law (MEM-05).

## 4. Normalization & Consistency

- **MRG-07 (MUST)** Post-merge normalization pass: formatting (project formatter),
  naming consistency (glossary/naming rules), terminology (pack glossary), cross-reference
  integrity (ids referenced exist), import/dependency ordering. Normalization is
  mechanical — it changes zero semantics, and QAE re-verifies after it.
- **MRG-08 (MUST)** Consistency sweep across the unified changeset: contract call-sites
  match contract versions, docs match behavior (docs-with-code pairing), registry entries
  match artifacts. The sweep output feeds QAE as evidence.
- **MRG-09 (MUST)** The merged changeset supersedes worker outputs as *the* review
  object: REV reviews the merge result + merge report, never the raw parallel branches
  (reviewing pre-merge work double-spends attention and misses interaction defects).
