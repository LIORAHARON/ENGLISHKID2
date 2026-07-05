---
id: AEG-SPEC-18
title: Folder Architecture
prefix: FLD
version: 1.1.0
status: Active
part-of: AEG-RS
last-updated: 2026-07-05
---

# Subsystem 18 — Folder Architecture

## Purpose

The tree is the physical truth of the platform: where law lives, where the runtime
breathes, where memory accumulates. Every folder below has one job, an owner subsystem,
and a hygiene rule. Nothing else may exist at these levels (mirror of the
`proj.english-kid` DIR discipline, platform-scale).

## 1. The Tree

```
/AEGIS/
├── README.md                  ← entry point (what AEGIS is, where to start)
├── RUNTIME-SPEC.md            ← master spec: invariants, risk spine, governance (AEG-RS)
├── spec/                      ← 18 normative subsystem specifications (this volume)
├── skill-framework/           ← the Skill Constitution (SKF volume): anatomy, contracts,
│   └── templates/               archetype templates, generator, validation — binding on
│                                every skill (added by FLD amendment v1.1.0)
│
├── registry/                  ← REALITY (INV-3): what exists, machine-readable
│   ├── skills/                ← one folder per skill: manifest.yaml + charter.md (L1/L2/L3)
│   │   └── CATALOG.md         ← generated human view (REG-08) — never hand-edited
│   ├── models/                ← model records (MDL-01): tiers, costs, clearances, fallbacks
│   ├── councils/              ← standing council charters: seats, quorum, veto conditions
│   └── taxonomies/            ← domains.yaml, artifacts.yaml, checkers.yaml,
│                                budgets.yaml, thresholds.yaml — the shared vocabularies
│
├── rules/                     ← platform LAW (packs bring their own on top, RUL §1)
│   ├── platform/              ← invariant elaborations + cross-domain defaults
│   └── domains/               ← per-domain default rulebooks (engineering, security…)
│                                — inherited free by young packs (RUL-02)
│
├── memory/                    ← curated institutional memory (MEM §1)
│   ├── decisions/  problems/  rejected/  experiments/
│   ├── research/   lessons/   roadmap/   reviews/
│   └── index/                 ← GENERATED retrieval indexes (doc-index, memory-index,
│                                skill-index per SRG-04)
│
├── runtime/                   ← the living state (task-scoped, prunable)
│   ├── tasks/<task-id>/       ← workspace: profile, ARS, bundle-manifest, plan,
│   │                            blackboard, artifacts, gate records, merge reports
│   ├── claims/                ← runtime-global claim leases (COM-04), per-repo partitions
│   ├── approvals/             ← human approval queue + delegation records (INV-8, DIR-15)
│   └── telemetry/             ← TEL metrics, skill/model scorecards
│                                (human-worker telemetry lives OUTSIDE worker-visible paths)
│
├── projects/                  ← mounts: one folder per pack — manifest + pointer to the
│   └── english-kid.mount.yaml   pack's own repository (packs keep their sovereignty;
│                                AEGIS holds the mount contract, not a copy)
│
├── templates/                 ← registered artifact templates (OUT-02): task profile,
│                                plan, council memo, options memo, merge report, …
│
└── tools/                     ← the platform's executable arm
    ├── checkers/              ← QAE checkers (registered in taxonomies/checkers.yaml)
    ├── indexers/              ← doc-index & memory-index builders (CTX-02)
    └── validators/            ← registry CI, rule-metadata lint, mount validation (SCL-05)
```

## 2. Folder Rules

- **FLD-01 (MUST)** One owner subsystem per folder (as annotated); files appear only
  under their owner. A new top-level folder is a spec amendment (RS-01), not a commit.
- **FLD-02 (MUST)** Generated vs authored is never mixed: `memory/index/`,
  `registry/skills/CATALOG.md`, and telemetry are generated (rebuilt, never hand-edited);
  everything else is authored and reviewed. Generated files declare their generator.
- **FLD-03 (MUST)** `runtime/tasks/` is prunable by policy: closed tasks reduce to their
  final artifact trail (profile, ARS, plan-final, decisions, gate records, deliverable
  pointers) after two quarters; blackboards and drafts are deleted — the trail is memory,
  not a landfill (mirrors `proj.english-kid` FLOW-005).
- **FLD-04 (MUST)** Pack repositories are sovereign: AEGIS's `projects/` holds mount
  manifests and pointers, never forks of pack content — one source of truth per document
  (INV-3), one owner per tree.
- **FLD-05 (MUST)** Secrets never live anywhere in this tree (COM-11); approval-queue
  records reference identities, never credentials.
