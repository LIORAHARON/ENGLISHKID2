---
id: DOC-GLOSS
title: Project Glossary
version: 1.0.0
status: Active
authority: Meta (vocabulary source of truth — DOCS-007)
owner: Technical Director
last-updated: 2026-07-05
---

# Project Glossary

## Why this document exists

Precision of language is precision of thought — and for stateless AI sessions, ambiguous
vocabulary is a defect vector. Every term below has exactly one project meaning. Governing
documents use these terms exclusively; new ambiguous terms are added here in the PR that
introduces them (DOCS-007).

| Term | Definition |
|---|---|
| **Activity** | The smallest playable learning unit: one instruction → interaction → feedback loop inside a mini-game (e.g., "find the letter A among 3 balloons"). |
| **Adaptivity** | The core-owned mechanism that adjusts scaffolding depth, choice count, and distractor similarity per child performance (EDU-5). Invisible to the child. |
| **Artifact** | A typed, committed document produced by a workflow stage (Feature Brief, Design Doc, Tech Plan, QA Report, Options Memo, Release Record, Escape Analysis). |
| **Artifact trail** | The complete set of a task's artifacts under `docs/tasks/<task-id>/` (FLOW-003) — the audit answer to "how did this ship?" |
| **Atlas** | A packed texture page combining many sprites, scoped by usage (ASSET-010), ≤ 2048². |
| **Bridge** | The typed event layer that is the *only* communication channel between `app/` (shell) and `game/` (runtime) (ARCH-002). |
| **Budget (hard / target)** | A numeric limit in DOC-PS. *Target* = design-to value; *hard* = release-blocking floor/ceiling. |
| **Content pack** | A schema-validated, versioned data unit (letters, words, VO refs, configs) that ships and caches independently (DIR-011). |
| **Core** | The pure TypeScript domain layer (curriculum, mastery, progression) with zero engine/DOM imports (ARCH-001, COD-3). |
| **Degradation ladder** | The ordered feature-reduction steps D0–D4 that trade beauty for frame rate, never function (DOC-PS §6, PER-4). |
| **Escape analysis** | The 72-hour post-mortem for any defect that reached production: which gate should have caught it + the check added so its class cannot recur (MAI-5). |
| **Gate (G0–G7)** | A boolean checkpoint between workflow stages with measurable criteria (DOC-QS §2). Work does not proceed past a red gate. |
| **GMC (Game Module Contract)** | The single interface every mini-game implements: metadata, content schema, asset manifest, lifecycle, learning events, difficulty inputs (ARCH-007). |
| **Guardian** | The always-active governance skill holding veto power over child-safety and privacy concerns (DOC-SKILL §3, SKL-011). |
| **Idle-help ladder** | The escalating no-input response: repeat instruction → demonstrate → highlight/rescue (UXP-4, ANIM-006). |
| **Install ID** | The only identifier we hold: random, locally generated, rotates on reset, linked to nothing external (PRIV-004). |
| **Invariant** | One of the ten non-waivable constitutional guarantees (DOC-CONST §14). |
| **Lead skill** | The single skill accountable for a task's current stage artifact (SKL-009). |
| **Locale pack** | A content pack carrying one locale's strings + VO + variant assets (L10N-005). |
| **Mastery states** | The per-letter skill progression: `exposed → recognizes → names → knows-sound → applies` (EDU-1). |
| **Mini-game (module)** | A self-contained gameplay unit under `game/modules/<id>/` implementing the GMC (ARCH-008). |
| **Options memo** | The escalation artifact: 2–3 analyzed options + recommendation, prepared so the owner decides between alternatives, never faces a raw question (SKL-020). |
| **Parent gate** | The adult-verification barrier before settings, links, purchases, microphone, and data controls (PRIV-005, Invariant 6). |
| **Pipeline (asset)** | The scripted, reproducible transformation `assets-src/` → `public/` (ASSET-001). Hand-copied shipped assets are forbidden. |
| **Pool** | A bounded, pre-warmed collection of reusable game objects; the only legal source of repeatedly spawned entities (MEM-005, SPRITE-001). |
| **Registry** | A generated-or-validated single source of truth for a numerous thing: assets, events, content IDs, strings, bridge events, skills (SCA-2, DOCS-003). |
| **Release train** | The fixed-cadence release vehicle; it departs on schedule with whatever is DOD-done (REL-006). |
| **Resident (asset)** | An asset intentionally kept in memory across scenes (global UI, guide character), registered as such in the manifest (MEM-001). |
| **RUM** | Real User Monitoring — the sampled field performance telemetry (DATA-011). |
| **Scaffold** | Graduated help toward success: highlight, model, reduce choices — the response to errors (EDU-4). |
| **Scene** | An engine-side screen unit with the mandatory lifecycle contract `init → preload → create → update → shutdown → destroy` (SCENE-001). |
| **Shell** | The React application layer: menus, profile selection, parent area, routing (`app/`). |
| **Skill** | A versioned, chartered expertise unit activated per task under DOC-SKILL. Not to be confused with a child's learned skill (use *mastery* for that). |
| **Soak test** | The scripted 30-minute all-scenes session verifying heap/texture stability (MEM-010). |
| **Task class** | The size/rigor category XS–XL or Hotfix that right-sizes the workflow (DOC-FLOW §3). |
| **Tier (A/B/C)** | Device capability bands; **Tier C is the floor** all budgets are written against (DOC-PS §1). |
| **VO (voice-over)** | Recorded speech assets — the primary instruction channel (UXP-1). Every VO line is a registered key with per-locale files (AUDIO-005). |
| **Waiver** | A time-boxed, logged permission to violate a MUST rule (CR-00 §3). Never applicable to invariants. |
| **Watch window** | The armed observation period after a production deploy, with automatic rollback triggers (REL-005). |
| **Zero-defect class** | The eight defect categories that block at every gate regardless of urgency (DOC-QS §4). |
