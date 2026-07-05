# ADR-002 — Application Shell Framework: React 18

| Field | Value |
|---|---|
| Status | **Proposed** (owner ratification required — blocks first code) |
| Date | 2026-07-05 |
| Deciders | Project Owner + Technical Director |
| Rules touched | ARCH-019 stack table; PERF-013/015/016; DOC-PS §5 shell budget |

## Context

The shell (`app/`) renders menus, profile selection, and the parent area — standard UI
work, inert during gameplay (PERF-013). Needs: route-level code splitting (PERF-016),
accessibility tooling maturity (A11Y-015), RTL readiness for the parent area (L10N-003),
and maximum AI-generation reliability (AIC-1). Budget: shell entry ≤ 200 KB gz hard
including framework (DOC-PS §5).

## Options considered

### Option 1 — React 18
- **Pros:** deepest public corpus → most reliable AI-generated code by a wide margin;
  first-class a11y ecosystem (testing-library, axe integrations); mature router-level
  splitting; RTL patterns well-trodden; hiring/future-contributor availability.
- **Cons/Costs:** ~45 KB gz runtime (~22% of shell budget); re-render discipline needed
  (PERF-013) — mitigated by the shell being intentionally boring and small.

### Option 2 — Svelte 5
- **Pros:** smallest output; excellent performance by default.
- **Cons:** materially thinner AI corpus (more generation defects in practice); smaller
  a11y/testing ecosystem; compiler-magic debugging is harder for stateless sessions.

### Option 3 — Vanilla TS + Web Components
- **Pros:** zero framework bytes; no lock-in.
- **Cons:** we'd hand-build routing, state wiring, and focus management — the parent area
  is form-heavy and a11y-critical (A11Y-015), exactly where frameworks earn their bytes;
  highest long-term maintenance cost for the least product value.

## Decision

**React 18+** for the shell only. The game runtime never depends on React (ARCH-002);
`core/` never imports it (ARCH-001).

Decisive: the shell is not our differentiator — we buy reliability and a11y maturity with
45 KB, and spend our innovation budget on gameplay (COD-1).

## Consequences

- Shell budget discipline: with React aboard, shell app code must stay ≤ ~100 KB gz;
  heavy dependencies (UI kits, animation libs) are effectively banned from the shell
  (CODE-030 will bite).
- PERF-013 enforcement becomes a standing review item (no shell re-renders during play —
  verified via the dev overlay).
- State: Zustand as the minimal shell store (per ARCH-019 table) — confirmed here as part
  of the shell stack rather than a separate ADR (single conceptual decision: "boring
  React shell, minimal state").
- **Revisit trigger:** if the shell ever grows product-critical interactivity (unlikely
  by design), re-evaluate; otherwise none foreseen.
