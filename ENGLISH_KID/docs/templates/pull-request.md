<!-- TEMPLATE: Pull Request description (GIT-005). Every PR, every class — XS included.
     Sections marked (M+) may be omitted for XS/S only. -->

# <conventional title — e.g., feat(balloon-pop): add lowercase mode>

| Field | Value |
|---|---|
| Task | TASK-### (class: XS/S/M/L/XL/Hotfix) |
| Artifacts | links to brief/design/plan (M+) |
| ADRs implemented | ADR-### or — |

## What & why
<!-- 2–5 sentences. What changes for the child/parent/system, and why now. -->

## Rules applied (AIC-3, REV-005)
<!-- Chapters loaded: e.g., CR-04, CR-06, CR-12. Rules explicitly checked: e.g.,
     SCENE-001 cleanup, CODE-016 injected clock, MEM-004 listener pairs. -->

## Budget deltas (PERF-002) (M+)
| Metric | Before | After |
|---|---|---|
| | | |

## Failure points added → ERR-002 tier mapping
<!-- Every new await/fetch/parse: which tier absorbs its failure. "None added" is valid. -->

## Self-review confession (REV-003 — must be non-empty)
<!-- Least certain part; hardest part; which rule was closest to violated; what a hostile
     reviewer would attack first. An empty confession fails the gate by definition. -->

## Run-proof (REV-004)
<!-- For child-facing changes: what you ran, on what profile, + screenshot/recording. -->

## Checklists (when applicable)
- [ ] A11Y feature checklist (DOC-QS §G4) — child-facing UI
- [ ] Privacy delta (PRIV-007) — any data-surface change
- [ ] Registry diffs reviewed (assets/events/strings)
- [ ] Docs updated in-PR (DOCS-001)

## Waiver requests (CR-00 §3)
| Rule | Reason | Blast radius | Expiry (≤ 90d) |
|---|---|---|---|
| | | | |
