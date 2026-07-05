---
id: DOC-CR-11
title: Loading, Bundling & Offline Rules
version: 1.0.0
status: Active
authority: L1
prefixes: [LOAD, OFF]
last-updated: 2026-07-05
---

# Chapter 11 — Loading, Bundling & Offline

## Why this chapter exists

A preschooler's patience horizon is seconds, family bandwidth is unpredictable, and car
rides have no Wi-Fi. Loading architecture decides whether the product feels like a toy
that's always ready or a website that sometimes works. Numeric budgets live in DOC-PS §5;
these are the structural rules that keep them attainable forever.

## 1. Bundling & Code Splitting

- **LOAD-001 (MUST)** Bundle topology is explicit and budgeted:
  `shell` (entry, instant) → `engine` (Phaser chunk, deferred) → `module.<minigame>`
  (per mini-game, lazy) → content packs (data + assets, lazy). New top-level chunks
  require an ADR.
- **LOAD-002 (MUST)** The entry bundle contains no game engine, no mini-game code, and no
  gameplay assets. It renders the first interactive frame of the shell and starts warming
  the next step.
- **LOAD-003 (MUST)** The engine chunk begins loading in the background the moment the
  shell is interactive (predictive warm-up), and mini-game chunks prefetch on
  strong-intent signals (profile selected, world map shown) — via idle-time requests that
  yield to user-initiated traffic.
- **LOAD-004 (MUST)** Bundle-size budgets are enforced in CI (size-limit gate per chunk,
  DOC-PS §5). A red size gate is a failed build, not a warning.
- **LOAD-005 (MUST)** Dynamic imports are the only lazy-loading mechanism (no hand-rolled
  script injection); every dynamic import has a loading state and an ERR-002 T0/T2 failure
  path.
- **LOAD-006 (SHOULD)** Dependency additions are checked for ESM/tree-shaking quality
  as part of CODE-030; CommonJS-only packages need justification.

## 2. Asset Loading

- **LOAD-007 (MUST)** Every scene declares its manifest (MEM-001); loading a scene =
  loading its manifest; nothing fetches assets ad hoc mid-gameplay except pre-declared
  streaming classes (BGM, next-VO-line).
- **LOAD-008 (MUST)** Preload-next: while the child plays activity N, the runtime
  preloads activity N+1's delta (assets not already resident) during idle frames.
  Transition stalls due to unpreloaded assets are a defect class, tracked.
- **LOAD-009 (MUST)** Loading UX (PER-5): < 1 s — silent; 1–3 s — animated, truthful
  progress with the guide character; > 3 s (Tier C cold) — engineering defect. Progress
  bars never lie (no fake easing to 90%).
- **LOAD-010 (MUST)** All asset fetches go through a retrying loader (T0: 3 attempts,
  exponential backoff, then tier-up per ERR-002). Partial scene loads never render.

## 3. Caching & Delivery

- **LOAD-011 (MUST)** All static assets ship content-hashed with
  `Cache-Control: immutable, max-age=1y`; HTML/entry manifests ship short-lived
  (`no-cache`, revalidate). *Why:* this makes repeat visits ~free and deploys instant.
- **LOAD-012 (MUST)** Compression: Brotli (or gzip fallback) for text/wasm at the CDN;
  media formats are already-compressed and ship raw.

## 4. Offline (OFF)

- **OFF-001 (MUST)** The product is offline-first after first successful visit: service
  worker precaches shell + engine + core UI assets; a returning child can always reach the
  home screen and every *downloaded* activity with zero network.
- **OFF-002 (MUST)** Content packs are runtime-cached with an LRU budget (DOC-PS §5;
  initial cap 150 MB) and pinned classes (active letter set is never evicted).
  `navigator.storage.persist()` is requested after first meaningful engagement.
- **OFF-003 (MUST)** Offline is a designed state, not an error: undownloaded activities
  appear in a friendly "sleeping" visual state with an audio explanation — never a broken
  tile, never an error tier.
- **OFF-004 (MUST)** Save data is local-first always (STATE rules); nothing about being
  offline may block progress recording or mastery updates.
- **OFF-005 (MUST)** Service-worker update flow: new versions install in the background
  and activate on the next cold start — never mid-session. *Why:* a mid-play code swap is
  an un-debuggable state and a scary flicker for a child.
- **OFF-006 (MUST)** Telemetry and crash reports queue offline (bounded queue, oldest
  dropped first) and flush on reconnect (DATA-010).
- **OFF-007 (MUST)** The full offline matrix is e2e-tested (TEST-013): cold offline
  launch, mid-session drop, storage-pressure eviction recovery.
