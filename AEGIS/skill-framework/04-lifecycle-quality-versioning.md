---
id: AEG-SKF-04
title: Skill Lifecycle, Quality Standard & Versioning
prefix: LQV
version: 1.0.0
status: Active
part-of: AEG-SKF
last-updated: 2026-07-05
---

# Skill Lifecycle, Quality Standard & Versioning

## 1. Lifecycle (public names ↔ canonical machine)

The canonical state machine lives in the runtime (LCY §1) and is not duplicated here
(MEM-05 discipline). Skill-facing documents use the public aliases:

| Public name | Canonical state (LCY) | Meaning for authors |
|---|---|---|
| **Draft** | Draft (after Proposed) | charter under construction; not loadable |
| **Experimental** | Trial | runs on real tasks, outputs double-checked at gates |
| **Production** | Active | full assignment eligibility per tier/modes |
| **Deprecated** | Deprecated | no new assignments; consumers migrating |
| **Archived** | Archived | tombstoned; citations resolve, nothing loads |

- **LQV-01 (MUST)** Aliases never add states or transitions; `Proposed` and `Paused`
  exist canonically even though the public shorthand omits them (LCY governs).
- **LQV-02 (MUST)** Transition gates are the runtime's (LCY-01/02/07/08) **plus** the
  framework bar below: a skill cannot reach Experimental without passing static
  validation (VAL §1), nor Production without the full Quality Standard (§2).

## 2. Quality Standard — what makes a skill acceptable

- **LQV-03 (MUST)** **Acceptance checklist (all required before Production):**
  1. Anatomy complete — all 21 parts present, coherence rules SKA-22..25 green.
  2. Template conformance — instantiates a pinned archetype (SKF-09), no freeform drift.
  3. Footprint honesty — measured layers within declared ±15% (PRT-04 reference).
  4. Contract validity — all six contracts schema-valid; examples satisfy own contracts
     (an example violating the skill's output contract is an instant fail).
  5. Negative space real — non-responsibilities name actual neighbor skills; overlap
     scan against the registry clean (GEN-06).
  6. Probes adequate — self-test covers the mandatory probe classes (VAL-06).
  7. Trial evidence — ≥2 real tasks, zero skill-attributable gate failures (LCY-02).
  8. Portability — probes pass on ≥2 model families (PRT-05; Degraded-Mode waiver
     logged when only one family is available, DM-02 spirit).

## 3. Testing & Benchmarking

- **LQV-04 (MUST)** Three test levels, all mandatory:
  - **Static** — registry CI: schema, coherence, footprints, references (VAL §1).
  - **Behavioral** — self-test probes: briefing in → output asserted on *properties*
    (schema conformance, mandatory sections, refusal/escalation behavior) — never on
    exact strings, because hosts are non-deterministic (VAL-05).
  - **Field** — Experimental tasks with double-checked gates (LCY-02).
- **LQV-05 (MUST)** Benchmarking: every Production skill carries a scorecard
  (TEL-02) — QAE pass rate, review-findings density, escape rate, cost efficiency,
  citation rate (loaded-and-actually-used, LDR-11) — compared against its **category
  baseline** (median of Production skills in the category).
- **LQV-06 (MUST)** Cold-start baseline: while a category has <3 Production skills, the
  baseline is provisional (probe-suite results only) and marked as such — provisional
  baselines never trigger demotion (LCY-09), only observation.
- **LQV-07 (MUST)** Benchmarks are decision inputs, not vanity: crossing demotion
  thresholds triggers LCY-09; sustained excellence widens assignment eligibility
  (DIR-11 rotation still applies — no monopolies by scorecard).

## 4. Versioning

- **LQV-08 (MUST)** Semver per LCY-07 (patch = clarification; minor = added knowledge/
  checklist/probe; major = mandate/ownership/contract change), plus framework additions:
  - every version bump updates `CHANGELOG.md` (what changed, why, driven by which
    task/escape);
  - contract changes of any size are ≥ minor (consumers must notice);
  - major bumps re-run the full acceptance checklist and shadow mode (LCY-07).
- **LQV-09 (MUST)** Version pinning: in-flight tasks stay on their pinned version
  (LDR-06); registry always serves latest compatible at task start; skills pin
  `framework-compat` and `aegis-compat` ranges (SKF-11, RS-02).
