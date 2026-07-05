<!-- TEMPLATE: Tech Plan (Stage 2 — Planning, Gate G2/DoR). DOC-FLOW §4.
     Copy to docs/tasks/<task-id>-<slug>/plan.md.
     The plan must end TRUE: update it when reality deviates (G3 exit criterion). -->

# Tech Plan — <title> (TASK-###)

## 1. Impact map
<!-- Layers/modules touched, citing ARCH rules. New files and where they live (DIR rules). -->

## 2. Contract changes
| Contract (GMC / content schema / bridge event / save schema) | Change | Breaking? | ADR |
|---|---|---|---|
| | | | |

## 3. Work breakdown — PR slices (≤ 400 LoC each, GIT-006)
| # | Slice | Depends on | Est. |
|---|---|---|---|
| 1 | | | |

## 4. Test plan
<!-- Which suites gain what: unit (core), content validation, audio completeness,
     failure-path, scene smoke, migration fixtures, e2e, visual regression. New fixtures. -->

## 5. Performance forecast (PERF-002 baseline)
| Budget (DOC-PS) | Current | Expected after | Direction OK? |
|---|---|---|---|
| | | | |

## 6. Asset & VO production plan
<!-- Pipeline steps, who produces, provenance entries (ASSET-003), when they must land. -->

## 7. Rollout
<!-- Feature flag name (NAME-014), default state, removal date (ARCH-015);
     migration steps; staged rollout notes for XL. -->

## 8. DoR check (G2)
- [ ] DOR-001 goal traceable + class recorded
- [ ] DOR-002 design artifacts approved (M+)
- [ ] DOR-003 acceptance criteria testable; perf forecast above
- [ ] DOR-004 dependencies available or scheduled

## 9. Deviations log (filled during Implementation)
| Date | Deviation | Why | Plan updated |
|---|---|---|---|
| | | | |
