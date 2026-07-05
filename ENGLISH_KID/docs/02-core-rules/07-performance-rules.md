---
id: DOC-CR-07
title: Performance Rules
version: 1.0.0
status: Active
authority: L1
prefixes: [PERF]
last-updated: 2026-07-05
---

# Chapter 07 — Performance Rules

## Why this chapter exists

Numeric budgets live in DOC-PS (Performance Standards). This chapter holds the
*operational* rules — the daily habits that make those budgets reachable. A preschooler's
cause-and-effect learning depends on instant feedback (PER-1); performance work here is
curriculum work.

## 1. Measurement Discipline

- **PERF-001 (MUST)** Optimize only against measurements taken on a Tier C reference
  device profile (DOC-PS §1) — never against a developer machine. CPU 4×/6× throttling in
  DevTools is the minimum stand-in when hardware is unavailable.
- **PERF-002 (MUST)** Every task classified M+ (DOC-FLOW §3) records before/after numbers
  for the budgets it touches in its PR (frame time, bundle delta, memory delta).
- **PERF-003 (MUST)** A regression > 10% on any DOC-PS budget metric blocks merge, even
  while still inside budget. *Why:* budgets erode by a hundred 3% cuts.

## 2. Frame Discipline (game runtime)

- **PERF-004 (MUST)** Zero allocations in per-frame paths (update loops, input handlers,
  tween callbacks): no object/array/closure/string creation. Preallocate, pool (MEM rules),
  and reuse scratch objects.
- **PERF-005 (MUST)** No synchronous I/O, storage access, JSON parse/stringify, or
  layout-forcing DOM reads in frame paths. Defer to idle or scene transitions.
- **PERF-006 (MUST)** Delta time is clamped (e.g., max 100 ms) and all motion is
  delta-scaled. Tab-return must never teleport or tunnel game objects.
- **PERF-007 (MUST)** Per-frame work is budgeted by system (DOC-PS §3 frame breakdown);
  any system exceeding its share on Tier C gets a profiling task before new features land
  on top.
- **PERF-008 (MUST)** When hidden (`visibilitychange`): rendering pauses, audio mutes,
  timers suspend (PLAT-007). Background tabs consume ~zero CPU.
- **PERF-009 (SHOULD)** Expensive periodic work (mastery recalculation, save
  serialization, preloading) is time-sliced or scheduled on transitions/idle, never inside
  gameplay frames.

## 3. Rendering

- **PERF-010 (MUST)** Draw-call budget per DOC-PS; atlases grouped by scene (ASSET-010)
  so a scene renders from ≤ 3 texture sources; sprite batching preserved (no mid-batch
  texture/blend swaps from careless z-ordering).
- **PERF-011 (MUST)** No runtime texture generation/resizing in gameplay (no
  `generateTexture`, no canvas-to-texture per frame). Bake at build time via the pipeline.
- **PERF-012 (MUST)** Text objects are static or pooled; per-frame text re-layout is
  forbidden (numbers that tick use bitmap/pre-rendered glyph strategies if ever needed).
- **PERF-013 (MUST)** Shell (React) and game never animate simultaneously over each other;
  during gameplay the shell is inert (no re-renders — verified in dev overlay).
  *Why:* two render loops fighting is the classic hybrid-app jank source.
- **PERF-014 (SHOULD)** Camera/scene effects (blur, glow, post-FX) require a Tier C
  measurement before adoption and must sit on the degradation ladder (DOC-PS §6).

## 4. Shell Performance

- **PERF-015 (MUST)** Shell animations use `transform`/`opacity` only; no
  layout-triggering properties in transitions (ANIM-002).
- **PERF-016 (MUST)** Shell route components are code-split; the game engine chunk loads
  only on entering play (LOAD-003).
- **PERF-017 (SHOULD)** Parent-area lists (progress views) virtualize beyond 50 items.

## 5. Culture

- **PERF-018 (MUST)** Performance regressions discovered in the wild (RUM, DATA-012) are
  triaged with bug severity, not backlog-parked.
- **PERF-019 (MUST NOT)** No speculative micro-optimization that harms clarity without a
  measured budget problem. The order is: correct → clear → *measured* → fast.
