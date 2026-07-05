---
id: DOC-CR-12
title: State, Scenes & Sprites Rules
version: 1.0.0
status: Active
authority: L1
prefixes: [STATE, SCENE, SPRITE]
last-updated: 2026-07-05
---

# Chapter 12 — State, Scenes & Sprites

## Why this chapter exists

State is where "the child never loses progress" (Invariant 5) becomes engineering, and the
scene lifecycle is where most hybrid-game bugs (leaks, ghost listeners, double-input) are
born or prevented. This chapter fixes the ownership model: who may hold which state, and
what a scene owes the runtime at each lifecycle step.

## 1. State Ownership Model (STATE)

- **STATE-001 (MUST)** Single source of truth per domain, exactly one owner:
  - **Learning state** (mastery, history, schedule) → `core/`, persisted via StorageService.
  - **Profile & settings** → `core/` profile aggregate, persisted.
  - **Shell UI state** (route, menus) → shell store, ephemeral.
  - **Gameplay runtime state** (positions, combos) → owning scene/system, ephemeral,
    reconstructible.
  Duplicating owned state elsewhere requires a projection (read-only, derived).
- **STATE-002 (MUST)** Persistence contract: save schema is versioned
  (`schemaVersion` field), migrated forward via pure, tested migration steps (TEST-011),
  written atomically with a rolling backup (ERR-006).
- **STATE-003 (MUST)** Autosave triggers: every learning-progress event, scene exit,
  visibility-hidden, and a 60 s heartbeat during play. There is no "save button" concept
  anywhere (UXP-6).
- **STATE-004 (MUST)** Multiple child profiles (≥ 4 per device) with hard isolation:
  per-profile save trees, no shared mutable state, switch requires passing through the
  profile screen. Deleting a profile is parent-gated, double-confirmed, and wipes its data
  completely (PRIV-008).
- **STATE-005 (MUST)** Ephemeral gameplay state must be *reconstructible*: a mid-activity
  kill resumes at the activity start (not mid-physics), with progress-so-far already
  banked per STATE-003. Never attempt full mid-frame state resurrection.
- **STATE-006 (MUST)** No state in globals/window; no cross-scene communication via
  static fields. Cross-cutting state flows through `core/` or the bridge (ARCH-011).
- **STATE-007 (MUST)** Progression decisions (unlocks, next activity, difficulty) are
  computed only in `core/` from persisted learning state (ARCH-013). Scenes ask; they
  never decide.

## 2. Scene Lifecycle (SCENE)

- **SCENE-001 (MUST)** Every scene implements the full lifecycle contract:
  `init(data)` (validate typed scene input) → `preload` (manifest only) → `create`
  (build, wire, then enable input) → `update` (budgeted) → `shutdown` (MEM-003 checklist)
  → `destroy`. Skipping shutdown cleanup is a leak-class defect.
- **SCENE-002 (MUST)** All scene transitions go through a single **SceneDirector**
  system: it owns the transition choreography (out-animation, load, in-animation), input
  lockout during transition, and preload-next scheduling (LOAD-008). Direct
  `scene.start()` calls outside the director are forbidden.
- **SCENE-003 (MUST)** Scene input is disabled until `create` completes and the entrance
  settles (ANIM-010), and disabled again the frame a transition begins. *Why:* double-tap
  during transitions is the top source of duplicated state events in kids' games.
- **SCENE-004 (MUST)** Scene inputs are typed: every scene declares a payload type;
  payloads are validated in `init` (CODE-004). A scene never reaches into another scene's
  objects.
- **SCENE-005 (MUST)** Pause semantics are uniform: pause → gameplay timers freeze,
  audio ducks/stops per AUDIO-007, input restricted to resume affordance; resume → 300 ms
  grace re-entry cue. All scenes get this from a shared system, not bespoke code.
- **SCENE-006 (SHOULD)** Scenes are composed from systems (input, fx, audio hooks,
  pooling) rather than inheriting deep scene base-class hierarchies — composition over
  inheritance (CODE-017 spirit).

## 3. Sprite & Game-Object Management (SPRITE)

- **SPRITE-001 (MUST)** Spawnable sprites come from pools (MEM-005) via factories that
  fully reset state on acquire (position, tint, alpha, listeners, physics). Stale-state
  reuse bugs are prevented at the factory, not at call sites.
- **SPRITE-002 (MUST)** Depth management uses named layer constants
  (`LAYER.BACKGROUND < LAYER.GAMEPLAY < LAYER.FX < LAYER.UI < LAYER.OVERLAY`); numeric
  z-values inline are forbidden. Composite visuals use containers.
- **SPRITE-003 (MUST)** Interactive sprites define explicit hit areas per A11Y-003
  (generous, rectangular/circular — never alpha-precise for child targets).
- **SPRITE-004 (MUST)** No orphaned game objects: every created object is owned by the
  scene, a pool, or a container that the shutdown checklist reaches. Objects created in
  callbacks after shutdown must be impossible (guard pattern).
- **SPRITE-005 (SHOULD)** Texture-swap animations (frame changes) are preferred over
  object churn (destroy/create) for state changes on the same entity.
