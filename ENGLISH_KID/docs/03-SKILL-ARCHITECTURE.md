---
id: DOC-SKILL
title: Skill Architecture
version: 1.0.0
status: Active
authority: L1 (governs the L4 skill layer)
owner: Technical Director
last-updated: 2026-07-05
---

# Skill Architecture

## Why this document exists

This project will be operated largely by AI sessions. Raw model capability without
structure produces inconsistent, generalist output; a studio needs *specialists* with
defined mandates. A **skill** is a packaged unit of expertise — charter, knowledge,
procedures, and checklists — that an AI session activates to act as a specific specialist.
This document is the **architecture** of that system: how skills are shaped, ranked,
combined, versioned, and retired. It deliberately creates **zero skills** — skills are
authored later, under these laws.

---

## 1. Definitions

| Term | Meaning |
|---|---|
| Skill | A versioned expertise unit with a charter, activated during a task |
| Charter | The skill's contract: mandate, owned domains, inputs/outputs, escalation triggers |
| Domain ownership | Exclusive authority of one skill over a set of rule prefixes / decisions |
| Artifact | A typed document a skill produces/consumes (the only inter-skill channel) |
| Registry | `docs/skills/REGISTRY.md` — the authoritative list of skills, versions, states |

## 2. Position in the OS (inheritance)

Skills sit at **L4**. Every skill inherits, in force order: Constitution (L0) → Core Rules
(L1) → Standards (L2) → Workflow (L3). Consequences:

- **SKL-001 (MUST)** A skill may *tighten* higher-level rules within its domain (e.g., the
  performance skill may set stricter internal thresholds); it may never loosen them.
  A skill document contradicting a higher level is invalid at the point of contradiction.
- **SKL-002 (MUST)** Skills never duplicate higher-level content — they *cite* it
  (rule IDs), adding only domain expertise. *Why:* duplication forks the law; citations
  keep one source of truth.
- **SKL-003 (MUST)** Skills are validated against the OS on every OS amendment
  (DOC-CONST §15 step 5) and on every skill version bump.

## 3. Skill Taxonomy (three tiers)

### Tier G — Governance skills (always active, small, few)
- **`orchestrator`** — enforces the workflow: classifies tasks, sequences stages, invokes
  domain skills, verifies gate evidence. Never does domain work itself.
- **`guardian`** — child-safety & privacy sentinel: watches every task for Invariant/PRIV
  implications; holds **veto power** (see §6). Deliberately paranoid, deliberately narrow.

### Tier D — Domain skills (the specialists; planned initial set)
| Skill | Mandate (summary) | Owned rule domains |
|---|---|---|
| `game-design` | Mechanics, loops, difficulty, juice | GAM clauses; GMC spec |
| `education` | Curriculum, mastery model, pedagogy review | EDU clauses; SPEC-CURRICULUM |
| `ux-child` | Child interaction, flows, idle-help, parent gate UX | UXP clauses; A11Y-001…005 |
| `engine-runtime` | Scenes, systems, rendering, game-loop code | ARCH (game side), SCENE, SPRITE, PERF frame rules |
| `web-shell` | React shell, routing, parent area | ARCH (app side), shell PERF |
| `content-pipeline` | Schemas, packs, validation, registries | ARCH-004, DIR-011, content TEST rules |
| `art-assets` | Visual style, asset production/pipeline | ASSET, SPEC-ART |
| `audio-voice` | Audio direction, VO pipeline, mixing | AUDIO, ASSET audio rules, SPEC-VO |
| `performance` | Budgets, profiling, degradation ladder | PERF, MEM, LOAD, DOC-PS |
| `accessibility` | Child-a11y standards & audits | A11Y, ANIM-013…015 |
| `qa-test` | Test strategy, matrices, playtest protocol | TEST, QA stage of DOC-FLOW |
| `privacy-analytics` | Event registry, privacy checklists | DATA, PRIV, SEC (with guardian) |
| `release-ops` | CI/CD, releases, rollback | GIT, REL |

### Tier T — Task skills (thin, procedural recipes)
Step-by-step procedures composing Tier D knowledge for recurring jobs:
`new-mini-game`, `new-content-pack`, `perf-audit`, `release-run`, `escape-analysis`.
Task skills contain *process*, never *policy*.

- **SKL-004 (MUST)** Every skill belongs to exactly one tier; hybrid skills are rejected
  at registry review. *Why:* tier determines precedence and activation semantics.

## 4. The Charter (mandatory anatomy of every skill)

- **SKL-005 (MUST)** Every skill file contains, in order:
  1. **Identity:** name, tier, version, status, compatible OS version.
  2. **Mandate:** what it decides; explicit *non-goals* (what it must not touch).
  3. **Owned domains:** rule prefixes / specs it has authority over (registry-checked for
     uniqueness — every rule domain has exactly one owner).
  4. **Inputs / Outputs:** which artifacts it consumes and produces (typed, §7).
  5. **Activation triggers:** task types/keywords/paths that summon it (§10).
  6. **Checklists:** its gate-time checklists (referenced by DOC-QS).
  7. **Escalation triggers:** conditions under which it must stop and escalate (§8).
  8. **Knowledge:** domain wisdom — heuristics, patterns, pitfalls, references.
- **SKL-006 (MUST)** Charters are ≤ 500 lines. A larger skill is two skills.
  *Why:* skills load into finite context; bloated skills starve the actual task.

## 5. Interaction Model

- **SKL-007 (MUST)** Skills interact **only through artifacts** (§7) and the
  orchestrator's sequencing — never by silently editing each other's outputs. A skill
  disagreeing with an upstream artifact raises a structured objection (§6), it does not
  rewrite history.
- **SKL-008 (MUST)** Within one AI session, multiple skills may be active; the session
  must state, per major output, which skill's authority it acted under. *Why:* auditability
  of "who decided this" survives statelessness.
- **SKL-009 (MUST)** Every task has exactly one **lead skill** (assigned by the
  orchestrator per the routing table); other active skills are consulted. The lead owns
  artifact completeness for its stage.

## 6. Priority & Conflict Resolution

Conflicts are resolved by the first applicable rule, in order:

1. **SKL-010 (MUST)** Higher OS level wins (L0 > L1 > L2 > L3 > any skill).
2. **SKL-011 (MUST)** `guardian` veto: on child-safety/privacy grounds, `guardian`
   blocks any output regardless of other skills' positions. A veto is not negotiable
   between skills — it either stands or is overturned by the human owner explicitly.
3. **SKL-012 (MUST)** Domain ownership: within its owned domains, the owning skill's
   position beats any other skill's opinion (the performance skill defers to `education`
   on pedagogy, and vice versa).
4. **SKL-013 (MUST)** Cross-domain value conflicts resolve by the Constitution's priority
   order (DOC-CONST §13).
5. **SKL-014 (MUST)** Still unresolved (genuine trade-off, no dominant rule): escalate to
   the human owner with an **options memo**: 2–3 options, each with costs, risks, rule
   citations, and a recommendation. Skills never coin-flip constitutional trade-offs.
- **SKL-015 (MUST)** Every non-trivial conflict resolution is recorded in the task
  artifact trail; recurring conflicts (same pair, same theme, 3×) trigger an OS amendment
  proposal — recurring conflict means the law is ambiguous (AIC-6).

## 7. Communication Protocol (artifacts)

- **SKL-016 (MUST)** Typed artifacts (templates in DOC-FLOW §5): Feature Brief, Design
  Doc (GDD-lite), Tech Plan, Review Report, QA Report, Options Memo, Release Record,
  Escape Analysis. Each has required sections; a missing section is an incomplete
  artifact, which its consuming gate rejects.
- **SKL-017 (MUST)** Artifacts live in the repository (task folder per DOC-FLOW §5) —
  never only in conversation. If it isn't committed, it didn't happen (AIC-2).
- **SKL-018 (MUST)** Artifacts cite: constitution clauses, rule IDs, registry entries,
  and upstream artifacts. Uncited claims of authority are invalid.

## 8. Escalation to the Human Owner

- **SKL-019 (MUST)** Mandatory escalation triggers (any skill, any time):
  constitutional-invariant tension; budget change requests; new dependency/endpoint/data
  flow; child-facing content approval (Invariant 8); spending money; deleting user data;
  guardian veto override requests; genuine trade-offs per SKL-014.
- **SKL-020 (MUST)** Escalations use the Options Memo format — the owner decides between
  prepared options, never faces a raw open question without analysis.

## 9. Versioning & Compatibility

- **SKL-021 (MUST)** Skills are semver'd: patch = clarification; minor = added knowledge/
  checklist; major = mandate/ownership change. Major bumps require registry review
  (ownership uniqueness re-check) and TD approval.
- **SKL-022 (MUST)** Every skill pins its compatible OS major version. An OS major bump
  suspends all skills until each is re-validated (SKL-003) — stale expertise is worse
  than none.
- **SKL-023 (MUST)** The registry records: name, tier, version, state, owner, owned
  domains, last-validated date. The registry is the *only* source of "which skills exist."

## 10. Lifecycle (activation & deactivation)

States: `Proposed → Draft → Trial → Active → Deprecated → Retired`.

- **SKL-024 (MUST)** **Proposed:** anyone files a one-page proposal (gap it fills, owned
  domains requested, overlap analysis). TD approves domain grant.
- **SKL-025 (MUST)** **Draft → Trial:** the charter is complete (SKL-005) and the skill
  runs on ≥ 2 real tasks with its outputs marked *trial* (double-checked at gates).
- **SKL-026 (MUST)** **Trial → Active:** trial outputs passed gates without the skill
  itself causing rework; registry updated; routing table (activation triggers) updated.
- **SKL-027 (MUST)** **Runtime activation:** per task, the orchestrator activates the
  routing-table matches + guardian; any skill may also be explicitly summoned by the
  owner. Activated skills are listed in the task trail (SKL-008).
- **SKL-028 (MUST)** **Deprecated:** mandate absorbed elsewhere or obsolete; still
  loadable, warns on activation, routing table stops auto-activating it. ≤ 2 release
  trains later → **Retired:** archived, ownership tombstoned in the registry (like rule
  tombstones, citations must never dangle).
- **SKL-029 (MUST)** Skill performance is reviewed at escape analyses (MAI-5): if a
  defect passed through a skill's domain, that skill's checklist gains the missing check —
  skills learn the way the OS learns.
