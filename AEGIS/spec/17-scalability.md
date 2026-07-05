---
id: AEG-SPEC-17
title: Scalability & Federation
prefix: SCL
version: 1.0.0
status: Active
part-of: AEG-RS
last-updated: 2026-07-05
---

# Subsystem 17 — Scalability & Federation

## Purpose

Every subsystem was designed scale-aware; this spec collects the load-bearing answers to
the explicit targets — 100+ skills, 500+ documents, 50+ models, multiple humans, multiple
repositories, multiple products — and defines federation: how one runtime governs many
governed worlds.

## 1. Scale Targets → Mechanisms

| Target | Load-bearing mechanisms |
|---|---|
| 100+ skills | registry sharding by category (REG); layered charters (LDR-08) so cost grows with *activation*, not existence; routing tables generated from manifests; telemetry-driven demotion pruning the portfolio (LCY-09) |
| 500+ docs | Two-Layer Doc Law (CTX-01); generated doc-index with domain shards (CTX-02, CTX-09); curated reading-protocols as fast path; reference-graph hop caps |
| 50+ models | model registry + router + fallback chains (MDL); capability floors per risk keep quality; cost floors per class keep economics |
| Many workers | claims/leases (COM-04), DAG planning (PLN), watchdog reassignment on INV-2 statelessness — concurrency is safe because state is external |
| Multiple humans | humans are first-class workers: registered with capabilities and clearances, assigned through the same DIR mechanics, reviewing through REV, approving per INV-8. Human-latency asynchrony is planned around (PLN-12), and human telemetry is privacy-restricted (TEL-02) |
| Multiple repos | per-repo workspaces; cross-repo tasks get federated plans (§2) |
| Multiple products | Project Packs (§3) |

## 2. Cross-Repository Federation

- **SCL-01 (MUST)** A cross-repo task keeps ONE Task Profile, ONE Director, ONE budget
  envelope — and per-repo sub-plans whose gates run in each repo's own CI/context.
  Sync nodes coordinate cross-repo contract changes (interface-first, PLN-04).
- **SCL-02 (MUST)** IDs are globally namespaced from birth (`aegis:`, `proj.<pack>:`,
  `mdl.`, `skl.`) — federation must never require renaming (the `proj.english-kid`
  ARCH-018 lesson, platform-wide).

## 3. Project Packs (multi-product)

- **SCL-03 (MUST)** A pack mounts with a manifest: constitution + rules (RUL-09
  validated), registries, sensitive surfaces (ANA-05), quality bars, pack-local skills
  (REG-07), reading protocols (CTX-09), AEGIS-compat range (RS-02).
- **SCL-04 (MUST)** Pack isolation: tasks, memory scopes, and budgets are
  pack-partitioned; cross-pack knowledge flows only through platform memory
  (lessons generalized, not project data) — one product's data never leaks into
  another's context (clearance model, COM-11).
- **SCL-05 (MUST)** Mount-time validation is a real gate: schema, tighten-only audit,
  id-collision scan, doc-index build, invariant acknowledgment. A pack that fails
  validation mounts read-only (analyzable, not workable).

## 4. Organizational Scale Limits (honesty section)

- **SCL-06 (MUST)** Known ceilings and their designed responses:
  - **Director throughput** — one Director role per pack (or per major workstream);
    Directors coordinate as peers via federation plans; the Meta-Council arbitrates
    cross-pack resource conflicts.
  - **Review attention** — the scarcest resource at scale; QAE's checkable-coverage
    ratchet (RUL-12) is the pressure valve: law migrates from reviewers to machines.
  - **Memory growth** — curation cadence (MEM-04) and citation-based pruning (MEM-10)
    keep retrieval sharp; an unpruned memory is scheduled debt.
- **SCL-07 (SHOULD)** Scale changes are rehearsed: before onboarding the Nth pack /
  50th skill, a load retrospective (RS-04 agenda item) verifies the mechanisms above
  against actual telemetry rather than assuming the spec survived contact.
