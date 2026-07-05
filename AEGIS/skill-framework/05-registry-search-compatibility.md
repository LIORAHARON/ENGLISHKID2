---
id: AEG-SKF-05
title: Registry Extensions — Search, Tags, Dependencies, Compatibility
prefix: SRG
version: 1.0.0
status: Active
part-of: AEG-SKF
last-updated: 2026-07-05
---

# Registry Extensions — Search, Tags, Dependencies, Compatibility

## Purpose

The runtime registry (REG) defines the base manifest. This file adds the fields and
mechanics that make a 100+ skill catalog *navigable*: search, tags, dependency graphs,
ownership views, and compatibility resolution. Per REG-09, these extensions are as
binding as the base schema.

## 1. Manifest Extensions (added to the REG schema)

```yaml
skill:
  # …REG base fields (id, category, version, state, contracts, telemetry…)…
  template: {id: tpl.reviewer, version: 1.2.0}     # SKF-09 pin
  framework-compat: ">=1.0 <2.0"                    # SKF-11
  priority: {tier: high}                            # PRI-01
  engagement: {eligibility: [decision-maker, reviewer, advisor]}  # PRI-03
  tags: [web, budgets, tier-c, degradation]         # SRG-02 — free-form, curated
  search:                                           # SRG-03
    problem-statements:                             # "find me a skill that…"
      - "the app janks on old tablets"
      - "bundle size keeps growing"
  preflight: {level-default: smoke, full-on: [R2, R3]}   # VAL §2
```

- **SRG-01 (MUST)** `activation.mode` (REG base enum) is superseded by
  `priority.tier` + `engagement.eligibility`; the registry validator rejects manifests
  carrying the old field (no dual truth).
- **SRG-02 (MUST)** Tags are free-form but curated: the quarterly pass merges synonyms
  and prunes dead tags (taxonomy hygiene, CLS-05 spirit). Tags aid search only — they
  carry zero authority (authority = owned domains).
- **SRG-03 (MUST)** `search.problem-statements` are demand-side phrasings ("what hurts")
  — because assignment starts from problems, not from skill names. Every skill ships ≥2.

## 2. Search

- **SRG-04 (MUST)** The registry answers four query shapes, all served from generated
  indexes (`memory/index/skill-index.yaml`, rebuilt by `tools/indexers/`):
  1. **By capability verb** — "who can *design degradation ladders*?" (REG capabilities)
  2. **By domain/ownership** — "who owns rule prefix PERF?" (owned-domains map)
  3. **By problem** — semantic match over problem-statements + tags
  4. **By contract** — "who produces artifact type `perf-report`?" (output contracts)
- **SRG-05 (MUST)** Search results carry state + tier + scorecard summary — a searcher
  sees *trustworthiness*, not just existence (Experimental results are visibly marked).

## 3. Dependency & Ownership Graphs

- **SRG-06 (MUST)** Two generated graphs, rebuilt on every registry change:
  - **Dependency graph** — skill→skill (co-load), skill→tool, skill→knowledge-doc.
    Cycles fail CI (REG-05); orphaned dependencies (dep on Archived skill) fail CI.
  - **Ownership map** — domain→skill, exclusive (REG-02). The map IS the answer to
    conflict rung 2 (DIR-13) and council seat selection (CNC-04).
- **SRG-07 (MUST)** Owners: every skill names its accountable maintainer (REG base
  `owner`); ownerless skills auto-Pause after one unowned quarter — unmaintained
  expertise decays silently, so the registry makes decay loud.

```mermaid
flowchart LR
    subgraph "generated views (never hand-edited, FLD-02)"
      IDX["skill-index<br/>(search)"] --- DEP["dependency graph"] --- OWN["ownership map"] --- CAT2["CATALOG.md"]
    end
    M["manifests<br/>(registry/skills/*/manifest.yaml)"] -->|"tools/indexers"| IDX & DEP & OWN & CAT2
```

## 4. Compatibility Resolution

- **SRG-08 (MUST)** Load-time compatibility check (RTI preflight): skill's
  `aegis-compat` ∩ platform version ≠ ∅; `framework-compat` likewise; template pin not
  `template-stale` beyond grace (SKF-12); pack compat where pack-local (REG-07).
  Any miss → skill ineligible for assignment, surfaced in search as `incompatible`.
- **SRG-09 (MUST)** Compatibility is never "probably fine": ranges are explicit semver
  expressions; a missing compat field fails static validation (VAL §1) — silence is not
  compatibility.
