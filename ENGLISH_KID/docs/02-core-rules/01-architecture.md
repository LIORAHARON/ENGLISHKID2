---
id: DOC-CR-01
title: Architecture & Platform Rules
version: 1.0.0
status: Active
authority: L1
prefixes: [ARCH, PLAT]
last-updated: 2026-07-05
---

# Chapter 01 — Architecture & Platform

## Why this chapter exists

Architecture is the set of decisions that are expensive to reverse. For a product that must
grow to dozens of mini-games and hundreds of levels built partly by AI, the architecture's
job is to make the *cheap* path and the *correct* path the same path: clear layers, hard
boundaries, and contracts that scale by addition, not modification.

## 1. Layered Model

The application consists of five layers. Names are normative and used in folder structure (CR-02):

```
┌──────────────────────────────────────────────────────┐
│  app/     React shell: menus, parent area, routing   │
│  game/    Engine runtime (Phaser): scenes, systems   │
├───────────────────────  bridge/  ────────────────────┤
│           Typed event contracts app ⇄ game           │
├──────────────────────────────────────────────────────┤
│  core/    Pure TS domain: curriculum, mastery,       │
│           progression, adaptivity (NO engine/DOM)    │
│  services/ Ports & adapters: storage, audio,         │
│           telemetry, speech, clock, random           │
└──────────────────────────────────────────────────────┘
   content/  Schema-validated data packs (no code)
```

### Rules — Layers & Dependencies

- **ARCH-001 (MUST)** `core/` imports nothing from `app/`, `game/`, `bridge/`, the DOM,
  or any rendering/framework library. *Why:* the core is the portable, testable brain
  (COD-3); one illegal import destroys that property.
- **ARCH-002 (MUST)** `app/` and `game/` never import each other. All communication
  crosses `bridge/` as typed events. *Why:* enables independent lifecycles, testing, and
  future replacement of either side.
- **ARCH-003 (MUST)** All side-effectful capabilities (storage, network, audio device,
  microphone, clock, randomness) are accessed through `services/` interfaces (ports), with
  platform implementations as adapters. *Why:* testability (fake adapters) and portability
  (mobile wrappers swap adapters, not logic).
- **ARCH-004 (MUST)** `content/` contains data only — no executable code, no imports of
  code. Content references code capabilities by registered ID. *Why:* content scales to
  thousands of items and may be AI-generated; data cannot crash or exfiltrate.
- **ARCH-005 (MUST)** Dependency direction is one-way: `app/game → bridge → core`,
  `app/game → services → core` types. Cycles between top-level layers are forbidden and
  must be enforced by lint tooling.
- **ARCH-006 (SHOULD)** Each layer exposes a single public API surface (`index.ts` per
  module); deep imports across module boundaries are forbidden.

### Rules — Game Modules (mini-games)

- **ARCH-007 (MUST)** Every mini-game implements the **Game Module Contract (GMC)** — a
  single interface covering: metadata, required content schema, asset manifest, lifecycle
  hooks, learning-event emission, and difficulty inputs. The GMC spec (SPEC-GMC) is
  authored before the *second* mini-game exists.
- **ARCH-008 (MUST)** Mini-games are self-contained: own folder, own assets manifest, own
  content schema section, no imports from sibling mini-games. Shared behavior is promoted
  to `game/systems/` only after appearing in three modules (rule of three).
- **ARCH-009 (MUST)** A mini-game receives everything it needs (letter set, difficulty
  parameters, content) as validated input; it never reads global state directly.
  *Why:* this is what makes mini-games testable in isolation and content-driven.
- **ARCH-010 (MUST)** Adding a mini-game or a content pack must require zero modifications
  to core/engine code beyond registry registration. If it doesn't, the contract is
  deficient — fix the contract (via ADR), not the instance.

### Rules — Communication & Events

- **ARCH-011 (MUST)** Bridge events are declared in one typed registry with explicit
  payload types and direction (`app→game`, `game→app`). Untyped/string-ad-hoc events are
  forbidden.
- **ARCH-012 (MUST)** Events are facts or intents, not remote procedure calls:
  `game:activity-completed`, not `game:pleaseShowMenu`. The receiving side decides its
  own reaction. *Why:* keeps sides independently evolvable.
- **ARCH-013 (SHOULD)** Learning-relevant events (exposure, attempt, mastery change) flow
  through `core/` so pedagogy logic remains the single decision-maker for progression.

### Rules — General

- **ARCH-014 (MUST)** Singleton state is limited to registered services; no module-level
  mutable state elsewhere. *Why:* hidden singletons are the primary source of test flakiness
  and scene-leak bugs.
- **ARCH-015 (MUST)** Feature flags: any feature that is risky, experimental, or
  content-gated ships behind a flag with a default-off state and a documented removal date.
- **ARCH-016 (MUST)** Any architecturally significant decision (new layer, new dependency
  direction, new external service, deviation from this chapter) requires an ADR (CR-19).
- **ARCH-017 (SHOULD)** Prefer composition and plain functions in `core/`; classes are
  reserved for engine-side constructs where the engine idiom expects them (scenes, game objects).
- **ARCH-018 (MUST)** The save-data schema and all content IDs are designed globally
  unique and server-neutral. *Why:* SCA-3 — future sync/multiplayer must not require ID migration.

## 2. Reference Stack (pending ADR confirmation)

The approved candidate stack — to be confirmed as ADR-001…006 before the first line of code
(drafts exist in `docs/adr/`, status Proposed):

| Concern | Reference choice | Notes |
|---|---|---|
| Language | TypeScript (strict) | non-negotiable (COD-6) |
| Build | Vite | fast, standard |
| Shell UI | React 18+ | parent area, menus, routing |
| Game runtime | Phaser 3 (WebGL, Canvas fallback) | lazy-loaded chunk |
| Shell state | Zustand (minimal) | game state lives engine-side + core |
| Storage | IndexedDB via thin wrapper (`idb`) | LocalStorage only for tiny flags |
| Offline | PWA, Workbox service worker | CR-11 |
| Tests | Vitest + Playwright | CR-06 |
| Package manager | pnpm, Node LTS | lockfile committed |
| Hosting | Static CDN (decide in ADR-004) | immutable hashed assets |

- **ARCH-019 (MUST)** Changing any row of this table is an ADR, not a PR remark.

## 3. Platform Rules (PLAT)

- **PLAT-001 (MUST)** Mobile-first, touch-first: every feature is designed and tested on
  touch tablets before desktop. Mouse/keyboard is the secondary input, always functional.
- **PLAT-002 (MUST)** Support matrix (initial; maintained in SPEC-DEVICES): last 2 major
  Safari (iOS/iPadOS), last 2 Chrome/Edge, last 2 Firefox, Android WebView current-1.
  Features outside the matrix require graceful degradation, never breakage.
- **PLAT-003 (MUST)** The game renders at a fixed logical resolution (reference:
  1280×720) with letterboxed proportional scaling; UI-critical elements respect safe areas
  and notches. *Why:* one coordinate space keeps all layout, hitbox, and animation math sane.
- **PLAT-004 (MUST)** Landscape is the primary designed orientation; portrait shows a
  friendly audio-visual "rotate" prompt (no text-only). Per-game orientation exceptions
  require design-stage approval.
- **PLAT-005 (MUST)** The product is a PWA: installable, offline-capable after first visit
  (CR-11), with correct icons/splash. *Why:* home-screen presence is how children actually
  launch things.
- **PLAT-006 (MUST)** No browser-plugin, WASM-threading, or experimental-API hard
  dependencies. Progressive enhancement only.
- **PLAT-007 (SHOULD)** Visibility handling: on `visibilitychange` hidden — pause game,
  mute audio, autosave. On return — resume at a safe point with a gentle re-entry cue.
