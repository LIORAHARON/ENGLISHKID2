---
id: DOC-PS
title: Performance Standards
version: 1.0.0
status: Active
authority: L2
owner: Technical Director (performance domain)
last-updated: 2026-07-05
---

# Performance Standards

## Why this document exists

Budgets scattered across minds and PRs converge to whatever the newest device tolerates.
This document is the single ledger of numeric performance law: reference devices, budgets,
frame accounting, degradation, and the measurement protocol that makes the numbers mean
the same thing every time. Changing any number here is an ADR (PER-3, ARCH-016).

## 1. Reference Device Tiers

Budgets are defined against **Tier C**. Tiers are refreshed annually via SPEC-DEVICES (ADR).

| Tier | Represents | Reference profile (initial) |
|---|---|---|
| **A** | Current mid/high devices | 2023+ iPad / flagship Android / desktop Chrome |
| **B** | Common family tablet | 2020 iPad 8th gen / mid Android (4 GB RAM) |
| **C — floor** | Hand-me-down reality | 2017–2018 iPad (5th/6th gen, 2 GB) / Android Go-class (2 GB), Safari/Chrome current-supported, throttled 4G |

Emulation stand-in for Tier C during development: Chrome DevTools 6× CPU throttle +
"Fast 3G→4G" network profile. Real-device verification required at G6 for M+ tasks.

## 2. Budget Ledger (hard = release-blocking; target = design-to)

### Frame Rate & Responsiveness
| Metric | Target | Hard floor |
|---|---|---|
| Gameplay frame rate (Tier C) | 60 FPS sustained | ≥ 55 FPS p95; never < 30 for > 1 s (then degradation ladder engages) |
| Frame time p95 (Tier C) | ≤ 16.7 ms | ≤ 20 ms |
| Input → visual acknowledgment | ≤ 50 ms | ≤ 100 ms (UXP-3) |
| Input → audio acknowledgment | ≤ 100 ms | ≤ 150 ms |
| Long tasks (main thread, shell) | 0 > 200 ms | none > 350 ms outside load boundaries |

### Loading (Tier C, throttled 4G, cold unless noted)
| Metric | Target | Hard |
|---|---|---|
| First shell interaction (cold, first ever visit) | ≤ 3 s | ≤ 4 s |
| Home screen ready (warm/repeat visit, SW cached) | ≤ 1.5 s | ≤ 2 s |
| Enter first activity from tap (assets cold) | ≤ 2.5 s | ≤ 3 s |
| Scene-to-scene transition (preloaded path — LOAD-008) | ≤ 800 ms | ≤ 1.5 s |
| Lighthouse Performance (Tier B profile, prod build) | ≥ 90 | ≥ 85 |

### Memory (Tier C)
| Metric | Target | Hard |
|---|---|---|
| JS heap during gameplay | ≤ 120 MB | ≤ 150 MB |
| GPU texture memory resident (global + scene) | ≤ 96 MB | ≤ 128 MB |
| Decoded audio resident | ≤ 12 MB | ≤ 16 MB (per-scene ≤ 2 MB, ASSET-016) |
| 30-min soak heap growth (post-GC) | < 5% | < 10% (MEM-010) |

### Bundles & Network (gzip/brotli wire size)
| Chunk / metric | Target | Hard |
|---|---|---|
| Shell entry (JS+CSS, excl. engine) | ≤ 150 KB | ≤ 200 KB |
| Engine chunk (deferred) | ≤ 400 KB | ≤ 500 KB |
| Per-mini-game chunk (code) | ≤ 150 KB | ≤ 250 KB |
| First-session total transfer (to first celebration) | ≤ 8 MB | ≤ 12 MB |
| Repeat-session transfer (SW warm) | ≤ 300 KB | ≤ 1 MB |
| Content pack download (per letter-set pack) | ≤ 5 MB | ≤ 8 MB |
| Requests to first shell interaction | ≤ 15 | ≤ 25 |
| Offline cache LRU cap | 150 MB (OFF-002) | — |

### Rendering (Tier C, per gameplay scene)
| Metric | Target | Hard |
|---|---|---|
| Draw calls per frame | ≤ 60 | ≤ 100 |
| Texture sources bound per scene | ≤ 3 atlases (PERF-010) | ≤ 5 |
| Active particles | ≤ 150 | ≤ 300 (ladder D1 trims first) |
| Concurrent tweens | ≤ 40 | ≤ 80 |

## 3. Frame Budget Accounting (16.7 ms on Tier C)

| System | Share |
|---|---|
| Game logic + input | ≤ 4 ms |
| Animation/tweens/particles | ≤ 3 ms |
| Rendering (draw + GPU submit) | ≤ 6 ms |
| Audio orchestration | ≤ 0.5 ms |
| Everything else + headroom | ≥ 3 ms |

A system over its share on Tier C gets a profiling task before it grows (PERF-007).

## 4. Degradation Ladder (engages automatically on sustained frame misses; PER-4)

| Step | Action | Never touched |
|---|---|---|
| D0 | Full experience | — |
| D1 | Particles −50%, decorative ambient loops off | input latency, VO, learning content |
| D2 | Post-FX off, parallax off, spritesheet fps 24→12 for background actors | same |
| D3 | Render resolution scale 0.75, shadows/glows off | same |
| D4 | Static backgrounds, essential motion only (still meets ANIM pedagogy minimums) | same |

Ladder engagement is logged (LOG-002 `warn`) and surfaces in RUM (DATA-011); persistent
D2+ on a supported tier = performance defect ticket.

## 5. Measurement Protocol (numbers only count if measured like this)

1. **Build:** production build, flags at release values.
2. **Environment:** Tier C real device (G6/G7) or the emulation stand-in (development);
   cold vs warm stated; network profile stated.
3. **Scenarios:** the scripted session set (first-run; standard 10-min play loop across
   3 scenes; 30-min soak) — versioned in `tools/` as measurement scripts so every session
   measures identically.
4. **Record:** metric, value, device/profile, build hash — in the PR (PERF-002) and, at
   releases, in the Release Record.
5. **CI automation:** bundle-size gates per chunk (every PR); Lighthouse CI on preview
   deploys (every PR); full device-matrix numbers at G6/G7.
6. **Field truth:** RUM sample (DATA-011) — FPS distribution, load timings, ladder
   engagements — reviewed weekly (DATA-012); field p75 disagreeing with lab by > 20%
   invalidates the lab profile → recalibrate (ADR on tier definitions).

## 6. Governance

- Budgets change only by ADR with: motivation, field data, affected rules, migration of
  existing violations (PER-3).
- New feature classes (e.g., first physics-heavy game) get budget *allocations* from
  headroom at G1/G2 — headroom is spent deliberately, never discovered-gone.
- Every release records budget actuals vs ledger; two consecutive releases eating > 50%
  of remaining headroom on any metric triggers a performance-debt review.
