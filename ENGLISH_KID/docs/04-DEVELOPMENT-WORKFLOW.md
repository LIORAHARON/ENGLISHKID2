---
id: DOC-FLOW
title: Development Workflow
version: 1.0.0
status: Active
authority: L3
owner: Technical Director
last-updated: 2026-07-05
---

# Development Workflow

## Why this document exists

Quality at scale is a property of *process*, not of talent on a good day. This workflow is
the single lifecycle every piece of work follows — sized to the work (task classes), gated
at each stage (DOC-QS), and leaving an artifact trail that lets any future session
reconstruct *why* the product is the way it is. Invariant 10 makes this document binding:
no side doors.

## 1. The Pipeline

```
Idea → Design → Planning → Implementation → Optimization
     → Self-Review → QA → Delivery → Documentation → Maintenance
      (gates: G0 → G1 → G2 → G3 → G4 → G5 → G6 → G7 → continuous)
```

Stages may iterate locally (Design ⇄ Planning; Implementation ⇄ Optimization); they may
never be *skipped* — only collapsed by task class (§3).

## 2. Roles per Stage

The orchestrator skill sequences stages; each stage has a lead skill (SKL-009); guardian
watches all stages. Until skills are authored, the AI session acts under this document
directly, with the human owner as approver at G1, G5 (content), and G7.

## 3. Task Classes (right-size the process)

| Class | Examples | Mandatory stages | Artifacts |
|---|---|---|---|
| **XS** | Copy/tuning value, one-line fix | Impl → Self-Review → Delivery | PR only |
| **S** | Small fix/refactor, one file-cluster | + Planning (lightweight) + QA (targeted) | PR + mini-plan in PR body |
| **M** | Feature within existing systems | Full pipeline, single-artifact stages | Brief→Plan→QA report |
| **L** | New mini-game, new system | Full pipeline, full artifacts, playtest | All artifacts |
| **XL** | New architecture layer, schema-breaking change | Full pipeline + ADRs + staged rollout | All + ADR(s) |
| **Hotfix** | Production defect | Impl → Self-Review → QA(smoke) → Delivery | PR + escape analysis within 72h |

- **FLOW-001 (MUST)** The orchestrator (or session) classifies every task at intake and
  records the class in the PR/task trail. Misclassification discovered mid-flight →
  reclassify and backfill the missing stages *before* proceeding.
- **FLOW-002 (MUST)** Zero-defect classes (DOC-QS §4) and guardian review apply to ALL
  classes including XS and Hotfix.

## 4. Stage Specifications

### Stage 0 — Idea (Gate G0: worth designing?)
- **Purpose:** capture and qualify demand before any investment.
- **Activities:** write the **Feature Brief**: problem/opportunity; target learner outcome
  (cite SPEC-CURRICULUM once it exists); fun hypothesis (GAM clauses); rough scope; class
  guess; explicit *non-goals*.
- **Scoring:** Learning impact × Joy × Confidence ÷ Effort — scored coarsely (1–3 each);
  the backlog is ordered by this, owner may override with recorded reason.
- **Exit (G0):** brief complete; no invariant conflicts (guardian scan); owner (or
  standing priority list) admits it to Design.
- **Failure mode to guard:** ideas entering as "solutions" with no learner outcome —
  the brief template forces the outcome field first.

### Stage 1 — Design (Gate G1: right thing, well-designed?)
- **Purpose:** decide *what* we build and *why it teaches*.
- **Activities:** produce the **Design Doc (GDD-lite)**:
  learning objective + mastery states touched (EDU); mechanic & core loop (GAM);
  UX flow with screen-by-screen states incl. idle-help ladder (UXP, A11Y);
  audio script list (every VO line drafted — AUDIO-005);
  asset list draft (ASSET classes + budget estimate);
  a11y notes (A11Y checklist at design time);
  telemetry events to register (DATA-002);
  difficulty/adaptivity parameters (EDU-5);
  risks & open questions.
- **Reviews within stage:** education review (does it teach?), ux-child review (can a
  4-year-old use it alone?), guardian review (safety/privacy), feasibility sanity
  (engine-runtime + performance skills: any budget threat named now, not at G6).
- **Exit (G1):** all four reviews recorded in the doc; owner approves child-facing
  concept; telemetry events registered.

### Stage 2 — Planning (Gate G2: DoR)
- **Purpose:** decide *how*, cheaply enough to throw away if wrong.
- **Activities:** produce the **Tech Plan**: impact map (modules/layers touched, citing
  ARCH rules); contract changes (GMC/content schema/bridge events) flagged — each is
  ADR-triggering if breaking; asset & VO production plan (pipeline steps, owners);
  test plan (which suites, new fixtures); performance forecast (budgets touched,
  expected deltas — PERF-002 baseline); rollout notes (flags — ARCH-015, migration,
  staged rollout for XL); work breakdown into PR-sized slices (GIT-006).
- **Exit (G2):** DOR-001…004 all check; plan reviewed against loaded rule chapters
  (cited); slices sequenced.

### Stage 3 — Implementation (Gate G3: honest green)
- **Purpose:** build exactly the plan, at rulebook quality, in reviewable slices.
- **Activities:** branch per NAME-019; slice-by-slice PRs; tests written with (not after)
  code; content through the pipeline (never hand-placed); flags default-off; continuous
  local gate runs (typecheck/lint/tests before every push).
- **Discipline:** scope change discovered mid-build → back to Planning (update plan,
  re-gate G2 lightweight); never "while I'm here" scope creep (DEBT-006).
- **Exit (G3):** all slices merged behind flags or inert; CI green throughout; plan
  deviations documented in the plan (the plan ends true).

### Stage 4 — Optimization (Gate G4: budgets met on Tier C)
- **Purpose:** meet DOC-PS on the floor device *before* review, while context is fresh.
- **Activities:** profile on Tier C profile (PERF-001); frame budget per system
  (DOC-PS §3); memory snapshot & leak pass (MEM-010 mini-soak on touched scenes); asset
  audit (registry diff vs budgets — ASSET-020); bundle diff (LOAD-004); apply the
  degradation ladder where needed.
- **Exit (G4):** PERF-002 before/after table in PR; all touched budgets green; A11Y
  checklist passed (A11Y-017).

### Stage 5 — Self-Review (Gate G5: REV protocol)
- **Purpose:** catch what the maker's blindness hides; produce the honesty artifact.
- **Activities:** REV-001…005 in full (cold pass, adversarial pass, confession, run-proof,
  citations). For child-facing content: human owner review per Invariant 8 happens here.
- **Exit (G5):** self-review section complete in PR; confession non-empty; content
  sign-off recorded where applicable.

### Stage 6 — QA (Gate G6: verified on real matrix)
- **Purpose:** independent verification — different eyes (or at minimum a fresh session
  with the qa-test skill), real devices, real child lens.
- **Activities:** execute the class-appropriate test matrix (DOC-QS §G6): device tiers,
  offline matrix (OFF-007), audio-off completability (A11Y-010), interruption tests
  (UXP-6), parent-gate probing; regression suite; for L-class: **moderated child playtest**
  (protocol: 3–5 children in target age band, task-based observation, no leading, consent
  from parents, no recordings of children — findings as structured notes) (TEST-020).
- **Bug triage:** P0 = zero-defect class / blocks release; P1 = fix before train departs;
  P2 = next train; P3 = backlog with expiry. All triaged, none silently parked.
- **Exit (G6):** QA Report artifact: matrix results, playtest findings, open P2/P3 list
  accepted by owner.

### Stage 7 — Delivery (Gate G7: release)
- **Purpose:** ship safely, reversibly, observably.
- **Activities:** REL rules end-to-end — staging promotion, release checklist (DOC-QS
  §G7), flag flips per rollout plan, production smoke (first-run + resume on two tiers),
  telemetry watch window (crash-free, perf RUM) with rollback triggers armed (REL-005),
  changelogs (REL-007).
- **Exit (G7):** Release Record committed (version, checklist evidence, watch-window
  results, rollback plan).

### Stage 8 — Documentation (continuous, verified at close)
- **Purpose:** the repository ends the task *truer* than it started.
- **Activities:** DOCS-001 sweep — affected docs, registries, ADR links, glossary; task
  artifact trail complete (§5); memory notes for future sessions (project-level learnings
  → OS amendment proposals, not tribal knowledge).
- **Exit:** documentation checklist in PR/task trail checked; DOC-INDEX untouched-or-updated.

### Stage 9 — Maintenance (standing cadences, not per-task)
- **Weekly:** telemetry review (DATA-012): crash-free, perf distributions, funnel/learning
  anomalies → tickets.
- **Monthly:** debt review (DEBT-009); dependency minors (DEBT-007).
- **Quarterly:** docs staleness audit (DOCS-008); rollback rehearsal (REL-004);
  device-matrix refresh (SPEC-DEVICES); OS retrospective (what did the process itself cost
  us this quarter? → amendments).
- **Per escaped defect:** Escape Analysis within 72h (MAI-5): which gate should have
  caught it → add the check (rule, test, or checklist item) → DEBT-010 if deferred.

## 5. The Task Artifact Trail

- **FLOW-003 (MUST)** Class M+ tasks keep artifacts under `docs/tasks/<task-id>-<slug>/`:
  `brief.md`, `design.md`, `plan.md`, `qa-report.md`, plus memos. XS/S embed their trail
  in the PR description. Templates for all artifacts live in `docs/templates/` (DOC-TPL)
  and are used as-is; structural changes to templates follow the amendment process
  (DOC-CONST §15).
- **FLOW-004 (MUST)** An artifact is *the* record: decisions made in chat/thought and not
  written into an artifact do not exist (SKL-017, AIC-2).
- **FLOW-005 (SHOULD)** Trails of shipped tasks are pruned to their final versions after
  two trains (keep the decisions, drop the drafts) — the trail is memory, not a landfill.
