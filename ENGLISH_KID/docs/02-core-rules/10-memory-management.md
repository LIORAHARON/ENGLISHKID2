---
id: DOC-CR-10
title: Memory Management Rules
version: 1.0.0
status: Active
authority: L1
prefixes: [MEM]
last-updated: 2026-07-05
---

# Chapter 10 — Memory Management

## Why this chapter exists

Our floor devices are old tablets with 2 GB RAM, where the browser kills greedy tabs
silently — which a child experiences as "the game vanished." Sessions are also long and
scene-hopping, so leaks compound. Memory here is a budgeted resource with an owner
(the scene) and an audit trail (the manifest).

## Rules

- **MEM-001 (MUST)** Scene asset manifest: every scene/module declares the assets it
  loads; on shutdown, everything the manifest marked scene-scoped is unloaded — textures,
  atlases, audio buffers. Global assets (core UI atlas, guide character) are explicitly
  registered as resident.
- **MEM-002 (MUST)** Resident set is budgeted (DOC-PS §4): global resident + current scene
  ≤ budget on Tier C. The dev overlay displays the live estimate; exceeding logs a `warn`.
- **MEM-003 (MUST)** Lifecycle hygiene checklist on every scene shutdown: kill tweens and
  timelines, remove all event listeners, stop and release scene-scoped sounds, destroy
  spawned game objects, clear per-scene caches. The scene smoke test (TEST-010) asserts this.
- **MEM-004 (MUST)** Listener discipline: every `on` has a paired `off` (or scene-scoped
  auto-cleanup); anonymous inline handlers on long-lived emitters are forbidden — named
  handlers only, so removal is possible and verifiable.
- **MEM-005 (MUST)** Pooling: any object spawned repeatedly (letters, balloons, particles,
  floating rewards) comes from a bounded pool with a declared max size. Pools pre-warm at
  scene start (avoids first-spawn hitch) and never grow past their max.
- **MEM-006 (MUST)** No unbounded collections: every cache, queue, and history buffer
  declares a max size and an eviction policy at creation. "We'll never have that many" is
  not a policy.
- **MEM-007 (MUST)** Singletons/services hold no per-scene or per-activity object
  references; anything scene-scoped they need is passed in and released. *Why:* a service
  holding a scene reference is the classic whole-scene-graph leak.
- **MEM-008 (MUST)** Audio memory: decoded buffers are scene-scoped (ASSET-016); VO files
  release after playback (LRU cache with small cap); BGM never holds more than the current
  and next track.
- **MEM-009 (MUST)** Object URLs, canvases, and decode-time intermediates are revoked or
  released immediately after use.
- **MEM-010 (MUST)** Soak criterion: a scripted 30-minute session cycling all scenes must
  show < 10% JS-heap growth after GC and zero texture-count growth between identical
  scene revisits. Runs pre-release (DOC-QS §G6) and on demand.
- **MEM-011 (MUST)** Leak triage: any confirmed leak is P1 (blocks next release), because
  leaks compound silently on exactly the devices we can't observe.
- **MEM-012 (SHOULD)** Prefer texture tinting/compositing over per-variant textures for
  recolors; prefer re-use over re-load between adjacent scenes (transition-aware
  keep-alive list).
