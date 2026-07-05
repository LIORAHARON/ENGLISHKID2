---
id: DOC-CR-02
title: Folder Structure Rules
version: 1.0.0
status: Active
authority: L1
prefixes: [DIR]
last-updated: 2026-07-05
---

# Chapter 02 — Folder Structure

## Why this chapter exists

In an AI-heavy workflow, the folder tree *is* the architecture diagram every session
actually reads. A predictable tree means an AI (or a new developer) can find, place, and
scope any file without asking. Ambiguity about "where does this go" is how layering dies.

## 1. Canonical Tree (created incrementally, never ahead of need)

```
/                        repo root: CLAUDE.md, configs, lockfile
/docs/                   the OS, specs, ADRs (docs/adr/), templates
/src/
  /app/                  React shell
    /routes/             route-level screens (parent area, home, game host)
    /components/         shell-only UI components
    /state/              shell stores
  /game/
    /scenes/             Boot, Preload, Home, GameHost, per-mini-game scenes
    /systems/            shared runtime systems (audio director, input, fx, pooling)
    /modules/            mini-games: /modules/<minigame-id>/ (self-contained, ARCH-008)
  /core/                 pure domain: curriculum, mastery, adaptivity, progression
  /bridge/               event contract registry + bus
  /services/             ports + adapters: storage, audio, telemetry, speech, clock, rng
  /content/              content packs (JSON/TS-data) + /schemas/
  /styles/               shell styling tokens & global styles
/assets-src/             SOURCE assets (raw PSD/WAV/SVG…) — never shipped, may be git-LFS
/public/                 SHIPPED static output of the asset pipeline (atlases, audio, fonts)
/tools/                  build & content pipeline scripts (asset packing, validation)
/tests/                  e2e (Playwright); unit tests are colocated
```

## Rules

- **DIR-001 (MUST)** Every file lives in exactly one layer folder from the tree above;
  a new top-level folder requires an ADR.
- **DIR-002 (MUST)** Unit/integration tests are colocated: `foo.ts` + `foo.test.ts` in the
  same folder. Only e2e lives in `/tests/`. *Why:* colocated tests move, rename, and get
  deleted together with the code — nothing orphans.
- **DIR-003 (MUST)** Maximum folder nesting inside `src/` is 4 levels. Deeper nesting
  signals a missing module boundary.
- **DIR-004 (MUST)** A mini-game folder `game/modules/<id>/` contains everything private
  to it: scene(s), config schema, asset manifest, tests, README. Nothing outside imports
  from inside it except via its `index.ts` (module API).
- **DIR-005 (MUST)** `assets-src/` (heavy sources) and `public/` (optimized shipped files)
  are strictly separated; nothing lands in `public/` except through the asset pipeline
  (`tools/`), by hash-verified output. Hand-copied files into `public/` are a gate failure.
- **DIR-006 (MUST)** Generated files are never committed (except lockfiles and generated
  type declarations explicitly registered in CR-19 registries). Build output is disposable.
- **DIR-007 (MUST)** One module = one folder with a single `index.ts` public surface
  (ARCH-006). Barrel files that merely re-export entire trees ("mega-barrels") are
  forbidden. *Why:* mega-barrels destroy tree-shaking and hide dependency direction.
- **DIR-008 (SHOULD)** A folder exceeding ~12 files without an internal structure is due
  for a split; a folder with 1 file for over a phase is due for a merge.
- **DIR-009 (MUST)** Any folder whose purpose is not obvious from this chapter carries a
  3-line `README.md`: what belongs here, what must not, who owns it (which skill domain).
- **DIR-010 (MUST)** Do not create folders "for later." The tree grows with real files
  only. *Why:* empty scaffolding rots and misleads AI sessions about what exists.
- **DIR-011 (MUST)** `content/` is organized by pack, not by type:
  `content/packs/letters-core/…`, each pack self-describing with a manifest that names its
  schema version. *Why:* packs are the shipping/versioning unit for content.
- **DIR-012 (MUST)** `docs/adr/` files are numbered `ADR-###-short-slug.md`, immutable
  once accepted (superseding ADRs link back).
