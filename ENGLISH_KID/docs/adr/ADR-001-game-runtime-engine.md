# ADR-001 — Game Runtime Engine: Phaser 3

| Field | Value |
|---|---|
| Status | **Proposed** (owner ratification required — blocks first code) |
| Date | 2026-07-05 |
| Deciders | Project Owner + Technical Director |
| Rules touched | ARCH-019 stack table; LOAD-001 engine chunk; DOC-PS §5 engine budget |

## Context

We need a 2D web game runtime that: hits 60 FPS on Tier C (2017-era iPads, 2 GB Android)
per DOC-PS; supports WebGL with Canvas fallback (PLAT matrix); handles sprites, atlases,
tweens, particles, audio, input, and scene management out of the box; loads as a deferred
chunk ≤ 500 KB gz hard (DOC-PS §5); and — because the workforce is AI sessions (AIC-1) —
has deep, stable documentation and a massive public corpus so generated code is reliable.

## Options considered

### Option 1 — Phaser 3.x
- **Pros:** batteries included (scenes, loader, atlases, tweens, particles, audio, input,
  scale manager) matching CR-09/10/12 needs 1:1; WebGL+Canvas fallback built-in; mature
  (a decade of production kids' games); huge docs/examples corpus → highest AI-generation
  reliability; MIT.
- **Cons/Costs:** engine chunk ~350–450 KB gz — consumes most of the 500 KB hard budget;
  monolithic (tree-shaking limited); Phaser 4 transition on the horizon.

### Option 2 — PixiJS + custom framework
- **Pros:** smaller core (~100 KB gz); best-in-class rendering performance; modular.
- **Cons:** we would build scene lifecycle, asset lifecycle, audio, input, and scale
  management ourselves — exactly the layers where CR-10/12 bugs live; months of framework
  work before the first activity; our custom framework would have zero public corpus for
  AI sessions (violates the spirit of AIC-5 verification).

### Option 3 — DOM/CSS + GSAP (no canvas engine)
- **Pros:** tiny payload; native accessibility tree; trivially debuggable.
- **Cons:** particle/game-feel ceiling too low for the VIS-3 quality bar; per-node DOM
  cost collapses on Tier C with dozens of animated elements; game-loop discipline (PERF
  frame budget) is fighting the platform instead of using it.

### Option 4 — Godot / Unity web export
- **Cons (disqualifying):** 10–40 MB wasm payloads violate LOAD/DOC-PS §5 by an order of
  magnitude; iOS Safari wasm memory pressure on Tier C; opaque runtime vs our CSP (SEC-001).

## Decision

**Phaser 3.x (latest stable 3-line)**, loaded as the deferred `engine` chunk (LOAD-002/003).

Decisive: it is the only option that simultaneously meets the quality bar, the Tier C
reality, and the AI-workforce reliability requirement without months of framework
self-build. The bundle cost is real but fits the deferred-chunk budget.

## Consequences

- Engine chunk budget is ~80–90% consumed on day one → mini-game code must stay lean
  (per-module ≤ 250 KB gz hard) and LOAD-002 (no engine in entry bundle) is existential.
- We accept Phaser's audio as a starting point but wrap ALL access behind the Audio
  Director service (AUDIO-001, ARCH-003) so a swap (e.g., to Howler) is an adapter change.
- Tree-shaking limits mean we monitor engine version bumps' size in CI (LOAD-004).
- **Revisit triggers:** Phaser 4 reaches stable + ecosystem maturity (new ADR to migrate
  or stay); or Tier C measurements show the engine itself cannot hold 60 FPS.
