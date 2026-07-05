# ADR-006 — Build Toolchain Baseline: TypeScript strict + Vite + pnpm + Vitest/Playwright

| Field | Value |
|---|---|
| Status | **Proposed** (owner ratification required — blocks first code) |
| Date | 2026-07-05 |
| Deciders | Project Owner + Technical Director |
| Rules touched | ARCH-019 stack table; CODE-001/006; TEST-001/018; GIT-009 |

## Context

One decision: adopt a single coherent toolchain baseline for Phase 1. The pieces are
individually near-mandated by rules (TS strict by COD-6/CODE-001; a bundler with
first-class code splitting by LOAD-001/005; deterministic installs by GIT-010/SEC-004),
so the options below are evaluated as *bundles*.

## Options considered

### Option 1 — TypeScript (strict) + Vite + pnpm + Vitest + Playwright + ESLint/Prettier
- **Pros:** Vite: native dynamic-import splitting (LOAD-005), fast dev loop, first-class
  Phaser/React templates, Rollup production output with manual chunk control (LOAD-001
  topology is directly expressible). pnpm: strict node_modules (catches phantom deps —
  supply-chain hygiene, SEC-004), disk/speed wins, deterministic frozen installs. Vitest:
  Vite-native, fast, coverage built-in (TEST-002 floors enforceable). Playwright: the e2e
  standard, device emulation for the QA matrix. ESLint flat config + Prettier: CODE-006
  zero-warning regime, plus `eslint-plugin-boundaries`-style layer enforcement (ARCH-005).
- **Cons:** none material at our scale; Vite major upgrades occasionally move config.

### Option 2 — webpack/CRA lineage
- **Cons (disqualifying):** CRA abandoned; webpack config complexity buys nothing Vite
  lacks for us; slower loops tax every future session (velocity is a constitutional
  priority item #7, but free velocity is free).

### Option 3 — Bun-centric toolchain
- **Pros:** speed.
- **Cons:** Windows + CI maturity and ecosystem edge cases are not "boring technology"
  (COD-1) in 2026 for a child-critical product; test-runner ecosystem thinner than
  Vitest/Playwright.

## Decision

**Option 1**, with versions pinned at adoption time and upgraded per DEBT-007 cadence.
Node LTS. All layer-boundary lint rules (ARCH-001/002/005, DIR-007) configured from the
first commit — the toolchain *is* the rulebook's enforcement arm.

## Consequences

- CI (GIT-009) is implementable entirely on this baseline (typecheck → lint → vitest →
  content validation → build → size-limit → playwright → audit).
- ESLint boundary configuration becomes a Phase 1 setup task with tests of its own
  (a boundary rule that silently stops working is worse than none).
- **Revisit triggers:** Vite/Vitest major with breaking config (routine DEBT-007 work);
  Bun re-evaluation only if a measured toolchain bottleneck appears.
