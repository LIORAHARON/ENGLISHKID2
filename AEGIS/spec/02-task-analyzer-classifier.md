---
id: AEG-SPEC-02
title: Task Analyzer & Task Classifier
prefix: ANA, CLS
version: 1.0.0
status: Active
part-of: AEG-RS
last-updated: 2026-07-05
---

# Subsystem 02 — Task Analyzer (ANA) & Task Classifier (CLS)

## Purpose

Everything downstream — rules, skills, context, plan shape, review depth, model tier,
budget — keys off the **Task Profile**. If intake is sloppy, the whole runtime governs
the wrong thing at the wrong intensity. ANA turns raw demand into a structured, honest
profile; CLS labels it so the rest of the machine can route mechanically.

## 1. The Task Profile (canonical schema)

```yaml
task:
  id: T-2026-0113                # namespaced per project: proj.english-kid/T-…
  title: ""
  requester: owner|system|skill  # + identity
  intent: build|fix|improve|research|decide|review|content|operate|meta
  domains:                       # from CLS, multi-label
    - {name: frontend, confidence: 0.92, role: primary}
    - {name: accessibility, confidence: 0.71, role: secondary}
  class: XS|S|M|L|XL             # complexity (see §3)
  risk:
    flags: [prod-impact, privacy, irreversible, child-facing, spend,
            security-surface, data-migration, external-dependency]
    level: R0|R1|R2|R3           # computed per §4, pack-tightenable
  effort:
    estimate: {p50: 4h, p90: 9h}
    basis: [T-2026-0087, T-2026-0102]   # calibration references from MEM
    confidence: low|medium|high
  priority: P0|P1|P2|P3          # impact × urgency, strategic override logged
  dependencies:
    - {type: artifact|decision|external|resource, ref: "", state: ready|pending}
  deliverables:
    - {type: code-pr|doc|adr|report|design|asset|analysis, acceptance: ""}
  ambiguities: []                # MUST be empty before routing (ANA-06)
  degraded: true|false           # DM-04
```

## 2. Intent Detection

- **ANA-01 (MUST)** Intent is a single primary value (list above). Mixed demands are
  split into linked tasks — a "fix + refactor + document" request becomes three tasks
  with dependencies, because they carry different risk and review shapes.
- **ANA-02 (MUST)** `decide` intents (choices, trade-offs) never route to build workers;
  they route to the options-memo/ADR path — building before deciding is a classic waste
  pattern the runtime forbids structurally.

## 3. Complexity Detection

- **ANA-03 (MUST)** Complexity is scored on five dimensions, 1–5 each, rubric-anchored
  so independent analyzers converge (anchors maintained in `registry/taxonomies/`):

| Dimension | 1 | 5 |
|---|---|---|
| Breadth | one file/module | many modules / cross-repo |
| Novelty | done here before | no precedent in MEM |
| Coupling | isolated | touches contracts/schemas others depend on |
| Ambiguity | fully specified | goals themselves unclear |
| Blast radius | reversible locally | user-visible / hard to reverse |

- **ANA-04 (MUST)** Class mapping: sum 5–8 → XS, 9–12 → S, 13–17 → M, 18–21 → L,
  22–25 → XL. Class sets budget defaults (PLN §5) and artifact requirements (pack lanes).

## 4. Risk Analysis

- **ANA-05 (MUST)** Risk flags are detected from: intent, domains, touched paths
  (via impact hints), pack-declared sensitive surfaces (e.g., `proj.english-kid`
  declares child-facing content, data collection, parent gate as auto-R3 surfaces).
  R-level = highest of (flag-implied levels, blast-radius dimension, pack tightenings).
  The master §3 table then dictates all controls. R-level can only be *raised* manually,
  never lowered below computed (INV-1).

## 5. Ambiguity Protocol

- **ANA-06 (MUST)** Confidence below threshold (any domain < 0.6, or ambiguity dim ≥ 4,
  or acceptance criteria underivable) → ONE batched clarification round with the
  requester: numbered questions, each with a default-if-unanswered and the risk of the
  default. No drip-feeding questions; no proceeding on guessed intent for R2+.
- **ANA-07 (MUST)** Post-clarification residual assumptions are written into the profile
  (`assumptions:` list) — assumptions are reviewable objects, not silent context.

## 6. Effort, Priority, Dependencies, Deliverables

- **ANA-08 (MUST)** Effort estimates cite calibration tasks from MEM (same class/domain);
  p50 and p90 both required — single-point estimates are forbidden (they hide risk).
  Actuals are written back at task close; the calibration set is how estimates improve (INV-9).
- **ANA-09 (MUST)** Priority = impact × urgency on a 2×2, with strategic overrides by the
  owner logged as such. P0 preempts worker allocation (DIR-12).
- **ANA-10 (MUST)** Dependencies are enumerated with state; a task with `pending`
  hard-dependencies parks in the backlog rather than starting-and-stalling (planning
  defect prevention — mirrors `proj.english-kid` DOR-004).
- **ANA-11 (MUST)** Deliverables carry draft acceptance criteria at intake; the plan gate
  refines them; QAE/REV validate against them. No deliverable, no task.
- **ANA-12 (MUST)** Analyzer calibration audit: the auditor skill re-analyzes a monthly
  sample; class/R-level divergence beyond one step retrains the rubric anchors (INV-9).
- **ANA-13 (MUST)** Intake surface: demand enters through one queue (intake records under
  `runtime/tasks/`) accepting free-form requests — requesters are never required to speak
  schema; ANA structures for them. Every task exposes a status view (current stage, gate
  states, blockers, actuals vs p90) so the requester tracks progress without interrupting
  workers.

---

## 7. Task Classifier (CLS)

- **CLS-01 (MUST)** The domain taxonomy is registry-owned
  (`registry/taxonomies/domains.yaml`), versioned, extensible — never hardcoded. Base set:

```
engineering:  frontend, backend, infrastructure, architecture, performance,
              testing, security, deployment, data
product:      ux, game-design, educational, content, research, business, marketing
media:        graphics, animation, audio
governance:   documentation, accessibility, privacy, meta (changes to AEGIS itself)
```

- **CLS-02 (MUST)** Classification is multi-label with confidence and role
  (primary/secondary). Primary domains select lead-skill candidates; secondary domains
  seat consulting skills and add their review lenses (REV §2).
- **CLS-03 (MUST)** Labels map mechanically onward: domains → rule selectors (RUL-04),
  skill activation rules (REG), council seat charters (CNC), review matrix rows (REV).
  A label with no downstream mapping is a taxonomy defect flagged by CI.
- **CLS-04 (MUST)** `meta` classification (work on AEGIS: specs, registries, rules,
  skills) forces R ≥ R2 (RS-03) and seats the auditor skill.
- **CLS-05 (SHOULD)** Taxonomy hygiene: labels unused for two quarters are candidates for
  merge/retirement at the platform retrospective (RS-04) — taxonomies rot like code.
