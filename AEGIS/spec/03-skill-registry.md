---
id: AEG-SPEC-03
title: Skill Registry
prefix: REG
version: 1.0.0
status: Active
part-of: AEG-RS
last-updated: 2026-07-05
---

# Subsystem 03 — Skill Registry

## Purpose

With 100+ skills, "which expertise exists, what can it do, what may it touch, and what
does it owe" must be a database, not folklore. The registry is that database: the single
source of truth (INV-3) that assignment (DIR), loading (LDR), lifecycle (LCY), routing
(MDL), and QA all read mechanically.

## 1. The Skill Record (canonical schema)

Every skill = one folder `registry/skills/<skill-id>/` containing `manifest.yaml`
(this schema) + `charter.md` (layered knowledge, see LDR §3).

```yaml
skill:
  id: skl.perf-web                 # permanent, namespaced; project packs: proj.<p>.skl.<n>
  name: Web Performance Engineering
  category: engineering/performance # from the CLS taxonomy — one primary category
  version: 1.3.0                    # semver per LCY-07
  state: proposed|draft|trial|active|paused|deprecated|archived
  aegis-compat: ">=1.0 <2.0"        # RS-02
  owner: role-or-human              # accountable maintainer of the skill itself
  dependencies:                     # other skills whose L1 charters must co-load
    - {id: skl.web-frontend, reason: "shares perf-budget vocabulary"}
  capabilities:                     # verbs the skill may be assigned — matching keys
    - "profile web runtime performance against budget ledgers"
    - "design degradation ladders"
  limitations:                      # explicit non-goals — assignment guardrails
    - "does not decide UX trade-offs (owns numbers, not taste)"
  owned-domains:                    # exclusive authority (conflict rung 2, DIR-13)
    - "rule-prefix:PERF"            # uniqueness enforced registry-wide
  contracts:
    input:                          # what a briefing MUST contain for this skill
      requires: [task-profile, ARS, perf-budget-ledger, target-tier]
    output:                         # artifact types it may produce + their schemas
      produces: [perf-report, plan-slice, review-findings]
      schema-refs: [registry/taxonomies/artifacts.yaml#perf-report]
    review:                         # what reviews its outputs need beyond master §3
      self-obligations: ["numbers measured per ledger protocol, never estimated"]
    quality:                        # measurable bars its outputs must meet
      bars: ["every claim carries measurement provenance", "budget deltas tabled"]
  activation:
    triggers: [{domain: performance, min-confidence: 0.5},
               {risk-flag: prod-impact}, {path-glob: "**/perf/**"}]
    mode: lead-eligible|consult-only|governance-always-on
  deactivation:
    conditions: ["task lacks performance domain and no perf budget touched"]
  model-requirements: {min-tier: C2, preferred: C3}
  cost-class: standard              # micro|standard|extended — feeds DIR-09
  context-footprint: {L1: 120, L2: 900, L3: 4500}   # tokens per layer (LDR §3)
  data-clearance: [public, internal] # data classes it may see (COM §6)
  telemetry: {assignments: 0, qae-pass-rate: null, escapes: 0}  # maintained by TEL
```

## 2. Registry Rules

- **REG-01 (MUST)** A skill not registered (or not in a loadable state) cannot be
  assigned, loaded, or cited as authority. Ghost expertise is a governance defect (INV-3).
- **REG-02 (MUST)** Owned-domain uniqueness: every rule prefix, spec, or decision domain
  has exactly one owning skill. Registration/major-bump validation enforces this; overlap
  requests are resolved by the Director before entry.
- **REG-03 (MUST)** Contracts are binding: a briefing missing a skill's `input.requires`
  is rejected by the worker *before* work (garbage-in refusal is an obligation, not
  rudeness); outputs violating `output.schema-refs` fail QAE automatically.
- **REG-04 (MUST)** Capabilities/limitations are matching surfaces for DIR-09 — written
  as concrete verb phrases, not adjectives ("senior", "expert" are banned vocabulary).
- **REG-05 (MUST)** The registry is machine-validated in CI: schema validity, ownership
  uniqueness, dependency acyclicity, dangling refs, taxonomy membership, compat ranges.
- **REG-06 (MUST)** Skill records are code: changes flow through the pipeline (`meta`
  class, R≥R2 per CLS-04) with review — a poisoned skill charter is an attack vector
  (INV-10 adjacent; see COM §6).
- **REG-07 (MUST)** Project packs may ship pack-local skills (`proj.<p>.skl.*`); they
  join the same registry with a mount prefix, obey the same schema, and may tighten but
  never shadow platform skills' owned domains (INV-6).
- **REG-08 (SHOULD)** A generated human-readable catalog (`registry/skills/CATALOG.md`)
  is rebuilt from manifests — prose views are derived, never hand-edited (single source).
- **REG-09 (MUST)** The manifest schema is extended by the Skill Framework
  (`skill-framework/05`, prefix SRG): tags/search fields, engagement-mode eligibility
  (superseding this file's `activation.mode` enum), priority tier, preflight block, and
  template pinning. Framework extensions are as binding as this chapter.
