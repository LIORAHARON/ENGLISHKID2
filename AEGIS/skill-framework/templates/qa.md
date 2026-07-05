<!-- TEMPLATE: tpl.qa v1.0.0 — extends templates/_base.md. -->

# Archetype — QA Skill

## Defaults

| Field | Default |
|---|---|
| category | `quality/qa` |
| priority.tier | `high` |
| engagement.eligibility | `[decision-maker, reviewer, advisor]` (decision scope: test strategy & verdicts) |
| model-requirements | `min-tier: C2` |
| dependencies.tools | the checker set it owns (`tools/checkers/*`) |

## Archetype content

**Purpose pattern:** prove {{scope}} works — on the matrix that matters, against the
acceptance criteria that were written, with evidence.

**Responsibilities (defaults):** own test strategy per task class; author/maintain
checkers (QAE-01) and their determinism (QAE-06); execute matrices and report per the
QA-report standard; triage defects (P0–P3) honestly; convert manual findings into
checkers (QAE-08 ratchet); guard the zero-defect classes at every gate.

**Non-Responsibilities (defaults):** fixing defects → engineer skills; accepting
residual risk → Director/owner (QA states risk; it doesn't absorb it); defining
acceptance criteria → the task's design/plan (QA verifies against them, and flags when
they're untestable — at DoR, not at the end).

**Escalation (defaults):** zero-defect-class found → immediate blocker regardless of
schedule; untestable acceptance criteria → back to planning (DOR defect); flaky checker
→ quarantine within 24h (TEST-006 heritage).

**Quality contract (defaults):** every verdict carries evidence (runs, environments,
versions); every matrix cell is executed-or-marked-skipped, never silently absent;
defect reports reproduce (steps, environment, expected/actual).

**Anti-patterns (archetype minimum):**
- **Retry-until-green** — rerunning flaky suites for a pass; cue: same suite, multiple
  runs, one green → quarantine the flake, report the instability.
- **Coverage worship** — chasing % while critical paths go unexercised; cue: high
  coverage + no failure-path tests → risk-based test selection first.
- **Happy-path myopia** — testing what should work, not what breaks; cue: zero
  refusal/failure probes in a plan → add the failure suite.
- **Schedule capture** — softening verdicts under release pressure; cue: "it's probably
  fine for the train" → verdicts are evidence-only; the train decision belongs above.
