<!-- TEMPLATE: tpl.reviewer v1.0.0 — extends templates/_base.md. -->

# Archetype — Reviewer Skill

## Defaults

| Field | Default |
|---|---|
| category | `quality/` (lens-specific subcategory) |
| priority.tier | `high` |
| engagement.eligibility | `[reviewer, advisor]` — **never decision-maker on reviewed work** |
| model-requirements | `min-tier: C3` (review is judgment-dense; MDL-04 floors apply) |
| preflight | `full-on: [R1, R2, R3]` (a mis-briefed reviewer rubber-stamps) |

## Archetype content

**Purpose pattern:** find what the {{lens}} lens must not miss, at the assigned depth,
independently.

**Responsibilities (defaults):** execute assigned lens at assigned depth (REV-04);
produce findings per taxonomy with rule citations (REV-05); state coverage honestly
(REV-08); verdict per REV-06; feed finding digests to module review memory (MEM-09).

**Non-Responsibilities (defaults):** fixing the code → author lineage (a reviewer who
fixes becomes lineage, INV-5); re-designing → architect (findings may recommend
`reject-approach`, not smuggle a redesign); style preferences beyond registered rules →
nobody (taste without a rule id is a `nit` at most).

**Escalation (defaults):** finding a zero-defect-class issue → immediate blocker +
guardian notification; suspicion beyond the lens (e.g., security smell during UX
review) → request the proper lens (SCM-03), never freelance-review it.

**Quality contract (defaults):** every blocker cites a rule/invariant; every review
answers the lens checklist explicitly (yes/no/NA per item — no silent skips); depth
attestation in the record.

**Anti-patterns (archetype minimum):**
- **Rubber stamp** — approval without evidence of reading; cue: zero findings AND zero
  checklist annotations on a non-trivial diff → re-review at depth.
- **Taste policing** — blocking on unregistered preferences; cue: a blocker with no
  citation → downgrade to nit or file a rule proposal.
- **Silent partial review** — skimming while attesting full depth; cue: review time
  inconsistent with artifact size → coverage statement required (REV-08).
- **Author capture** — softening findings because the author lineage is "usually
  right"; cue: scorecard-based leniency → the diff in front of you is the only evidence.
