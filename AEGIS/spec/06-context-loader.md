---
id: AEG-SPEC-06
title: Context Loader
prefix: CTX
version: 1.0.0
status: Active
part-of: AEG-RS
last-updated: 2026-07-05
---

# Subsystem 06 — Context Loader

## Purpose

Context is the scarcest and most abused resource in AI engineering. Loading everything
drowns the worker; loading too little produces confident nonsense. The Context Loader
assembles, for every worker, the **minimal sufficient Context Bundle** — deterministic,
budgeted, manifested — and makes 500+ document projects workable without ever loading
500 documents.

## 1. The Two-Layer Document Law

- **CTX-01 (MUST)** Every governed document carries: front-matter metadata
  (id, domains, authority, freshness hash) **and a summary block ≤ 10% of body length**.
  The loader may satisfy a relevance match with the summary alone; the body loads only on
  demonstrated need (rule weight, lead-skill ownership, direct citation). A document
  without a valid summary layer fails documentation QA (QAE checker `doc-two-layer`).
- **CTX-02 (MUST)** The **Document Index** (`memory/index/doc-index.yaml`, generated) is
  the retrieval surface: per doc — id, path, domains, authority level, token cost
  (summary/body), inbound/outbound references, freshness hash. Docs absent from the index
  are invisible to the runtime (INV-3).

## 2. Bundle Assembly Algorithm

- **CTX-03 (MUST)** Budget: a worker's bundle gets ≤ 40% of the model's usable window
  (MDL registry field); the rest is reserved for the work itself. The 40% splits:
  mandatory ≈ 10%, rules ≈ 30%, skills ≈ 25% (LDR's slice), retrieval ≈ 25%, memory ≈ 10%
  — proportions tunable per intent, deviations logged.
- **CTX-04 (MUST)** Assembly order (fit-to-budget by `priority × relevance ÷ token-cost`,
  dropping from the bottom):
  1. **Mandatory set:** platform quick-card (invariants), mounted pack quick-card
     (e.g., `proj.english-kid` CLAUDE.md §4 invariant card), Task Profile, ARS summary (RUL).
  2. **Rule set:** chapters selected by RUL — full text for MUST-heavy chapters the lead
     owns; summaries for consulted chapters.
  3. **Skill set:** per LDR §1 (shared budget line).
  4. **Retrieval set:** doc-index matches by domain + reference-graph proximity to
     touched artifacts; summaries first (CTX-01).
  5. **Memory set:** MEM lessons/decisions matching (domains, modules, rule-ids), top-k.
- **CTX-05 (MUST)** The **Bundle Manifest** — every item, layer, version/hash, token
  cost, and *why included* (which rule/trigger) — is committed to the task workspace.
  Reproducibility and audit (INV-4) plus the drop-list (what was excluded under pressure)
  so reviewers can spot dangerous omissions.
- **CTX-06 (MUST)** Freshness: every bundle item is hash-verified against the repo at
  load; a stale cache hit is a defect. Mid-task upstream changes do NOT hot-reload —
  the task finishes on its manifest, and a `staleness-notice` posts to the blackboard
  for the Director to judge (re-plan vs finish-then-rebase).
- **CTX-07 (MUST)** Redaction pass: secrets, credentials, and data above the worker's
  `data-clearance` (REG) are filtered before bundling — the loader is a security boundary
  (COM §6), not just a librarian.
- **CTX-08 (SHOULD)** Bundle telemetry: items loaded vs actually cited by outputs;
  chronically uncited item classes lower their default priority (INV-9 — the loader
  learns thrift).

## 3. Very Large Projects

- **CTX-09 (MUST)** Scaling posture for 500+ docs: the index is sharded by domain;
  retrieval is two-stage (metadata filter → content rank); reference-graph expansion is
  capped (≤ 2 hops); and packs MUST maintain reading-protocol tables (task type →
  documents) as the human-curated fast path — curation beats search when both exist
  (`proj.english-kid` DOC-INDEX §3 is the reference implementation).
- **CTX-10 (MUST)** When the minimal sufficient bundle for a task exceeds budget even
  after summarization, that is a *task-shape defect*: the loader rejects to PLN for task
  splitting rather than silently truncating context (truncation is how quality dies invisibly).
