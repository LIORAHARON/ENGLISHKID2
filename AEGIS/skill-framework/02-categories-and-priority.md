---
id: AEG-SKF-02
title: Skill Categories & Priority System
prefix: CAT, PRI
version: 1.0.0
status: Active
part-of: AEG-SKF
last-updated: 2026-07-05
---

# Skill Categories & the Priority System

## 1. Categories (CAT)

- **CAT-01 (MUST)** Categories are the skill-side view of the domain taxonomy
  (`registry/taxonomies/domains.yaml`, CLS-01) — one registry, two consumers. A skill
  declares exactly one primary category (SKA-01); cross-domain reach is expressed through
  capabilities and activation triggers, never through multi-category identity.
- **CAT-02 (MUST)** Base category tree (extensible per CLS-01; additions are taxonomy
  PRs, not improvisation):

```
architecture/        system design, contracts, boundaries
engineering/         frontend · backend · infrastructure · deployment · data
performance/         budgets, profiling, degradation
security/            appsec, supply chain, incident response
quality/             qa · testing · review-lenses
product/             product-management · business · marketing · ux
game/                game-design · game-runtime
educational/         pedagogy, curriculum, learning science
media/               art · animation · audio
accessibility/       inclusive design, audits
research/            external research, experiments, evidence
documentation/       docs, registries, knowledge hygiene
ai/                  model evaluation, prompt/knowledge engineering, AI safety
governance/          director · guardian · auditor · orchestration
```

- **CAT-03 (MUST)** Category placement drives defaults: each category carries default
  priority tier, default mode eligibility, and default review lenses (defined in the
  archetype templates) — instantiated skills may tighten, never loosen (INV-6).
- **CAT-04 (SHOULD)** Category health is reviewed at retrospectives (RS-04): a category
  with zero active skills and zero demand evidence is dormant, not deleted (taxonomy
  stability beats tidiness).

## 2. The Priority System (PRI) — two orthogonal axes

The mission's eight labels are one system: four **tiers** (how important is this skill's
presence) × four **engagement modes** (what authority it exercises in a task). Conflating
them is how "important" skills end up making decisions they don't own.

### 2.1 Axis 1 — Priority Tier (presence & survival under pressure)

- **PRI-01 (MUST)** Every skill declares one tier (manifest, SRG schema):

| Tier | Meaning | Loader behavior (LDR-02) | Watchdog attention |
|---|---|---|---|
| `critical` | governance presence; absence endangers safety | never dropped from any bundle (L1 always) | highest |
| `high` | domain owners, lead-eligible | loaded whenever triggered; L2 for leads | high |
| `medium` | consultants | L1 under pressure, L2 on demand | standard |
| `low` | enrichment | first dropped, logged in manifest drop-list | minimal |

- **PRI-02 (MUST)** `critical` is earned, not chosen: only governance-category skills
  (guardian, auditor, director) may declare it, and the Meta-Council confirms. Tier
  inflation is audited — a bundle where everything is critical protects nothing.

### 2.2 Axis 2 — Engagement Mode (authority within a task)

- **PRI-03 (MUST)** Modes are assigned **per task** by the Director (DIR-09), within the
  skill's declared eligibility (manifest `engagement.eligibility`):

| Mode | Authority | Bound by |
|---|---|---|
| `decision-maker` | decides within its owned domains for this task | decision scope declared in plan; DIR rights table above it |
| `reviewer` | findings + verdicts on others' work | REV rules; never reviews own lineage (INV-5) |
| `advisor` | recommendations, non-binding | must be consulted where seated, may be overruled with recorded reason |
| `observer` | monitors; may file objections (COM-07) | never instructs, never blocks except via objection→ladder |

- **PRI-04 (MUST)** Mode discipline: acting above assigned mode (an advisor "deciding",
  an observer rewriting) invalidates the output and is a scorecard event. Authority in
  AEGIS is assigned, never assumed.
- **PRI-05 (MUST)** One `decision-maker` per decision scope per task: the plan (PLN)
  partitions decision scopes disjointly, exactly as claims partition files (COM-04).
  Overlapping decision scopes are a planning defect caught at the plan gate.
- **PRI-06 (MUST)** Standard pairings (defaults from archetypes): guardian = `critical` +
  observer-always (+ reviewer when seated, + veto per its charter); auditor = `critical` +
  observer/reviewer; domain owners = `high` + decision-maker-eligible; research skills =
  `medium` + advisor (research informs; it does not decide — COM-10 spirit).
