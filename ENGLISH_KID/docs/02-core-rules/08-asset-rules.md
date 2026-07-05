---
id: DOC-CR-08
title: Asset Rules
version: 1.0.0
status: Active
authority: L1
prefixes: [ASSET]
last-updated: 2026-07-05
---

# Chapter 08 — Asset Rules

## Why this chapter exists

This project will eventually hold thousands of assets, and assets — not code — will
dominate load time, memory, and visual quality. Assets therefore get an engineering
pipeline with the same rigor as code: sources, builds, budgets, registries, and reviews.

## 1. Pipeline & Registry

- **ASSET-001 (MUST)** Two worlds, one direction: sources live in `assets-src/`, shipped
  files in `public/`, and only the pipeline (`tools/`) moves between them (DIR-005).
  Every shipped asset is reproducible from a source + pipeline config.
- **ASSET-002 (MUST)** The **Asset Registry** (generated manifest) lists every shipped
  asset: ID, path, type, byte size, dimensions/duration, source file, license/provenance
  entry, and which scenes/packs reference it. Orphans (unreferenced assets) fail CI.
- **ASSET-003 (MUST)** **Provenance is mandatory:** every asset records origin (created
  by whom/which tool, license, model + prompt reference for AI-generated). No asset ships
  without a provenance entry. *Why:* legal safety and AI-content audit (Invariant 8).
- **ASSET-004 (MUST)** Asset filenames follow NAME-016 grammar; content-addressed hashes
  are added at build time for caching (LOAD-011), never hand-managed.

## 2. Images

- **ASSET-005 (MUST)** Shipped formats: WebP (quality preset per class: UI 90, sprites 85,
  backgrounds 80) with PNG fallback only where the support matrix demands it; SVG for
  shell-side flat icons. AVIF may be adopted via pipeline flag once matrix allows.
- **ASSET-006 (MUST)** Per-image budgets (pre-atlas): background ≤ 250 KB, character
  sheet ≤ 400 KB, UI element ≤ 60 KB. Exceeding requires art-pipeline rework, not a waiver.
- **ASSET-007 (MUST)** Source dimensions are authored at exactly the maximum display size
  × device pixel ratio 2. No 4K sources scaled down at runtime, no upscaled art.
- **ASSET-008 (MUST)** UI chrome uses 9-slice/tiling where possible; large flat areas are
  gradients/shapes at runtime or heavily compressed, never giant opaque PNGs.

## 3. Texture Atlases

- **ASSET-009 (MUST)** All gameplay sprites ship in atlases; loose sprite files are
  allowed only for images ≥ half an atlas page (backgrounds).
- **ASSET-010 (MUST)** Atlases are packed **by usage scope** — `atlas_core-ui` (global),
  `atlas_<minigame>` (per module), `atlas_<pack>` (per content pack) — so a scene loads
  only atlases it fully uses. Packing "all characters together" across scenes is forbidden.
- **ASSET-011 (MUST)** Atlas page limits: ≤ 2048×2048 (Tier C GPU safety), 2 px padding,
  trimmed transparent borders, rotation allowed. Power-of-two page sizes.
- **ASSET-012 (MUST)** Atlas packing is a pipeline step with committed config; editing an
  atlas by hand is forbidden.

## 4. Audio

- **ASSET-013 (MUST)** Shipped format: AAC/M4A primary + OGG fallback per support matrix.
  Loudness normalized (VO −16 LUFS, SFX −14 LUFS peak-safe, BGM −18 LUFS) by the pipeline.
- **ASSET-014 (MUST)** Encoding classes: VO mono 44.1 kHz ~96 kbps; SFX mono ≤ 48 kbps
  short clips; BGM stereo ≤ 128 kbps with defined loop points. Raw WAV never ships.
- **ASSET-015 (MUST)** SFX and letter-sound clips ship as **audio sprites** per scope
  (same scoping rule as atlases); VO instruction lines ship as individual files (they load
  lazily per activity and per locale).
- **ASSET-016 (MUST)** Per-scene audio budget: ≤ 2 MB decoded-equivalent resident
  (see MEM-008); BGM streams rather than fully decodes where the engine allows.
- **ASSET-017 (MUST)** Silence is trimmed (≤ 50 ms head/tail); VO files carry no
  padding — timing is orchestrated by the Audio Director (AUDIO rules), not baked-in gaps.

## 5. Fonts

- **ASSET-018 (MUST)** WOFF2 only, subset to used glyph ranges, ≤ 2 families / ≤ 4 faces
  total, preloaded with `font-display: swap` on the shell. In-game text uses pre-rendered
  or bitmap text where dynamic (PERF-012).
- **ASSET-019 (MUST)** Child-facing letterforms must match handwriting-education norms
  chosen in the Curriculum Spec (e.g., single-story 'a'); decorative fonts never carry
  instructional content.

## 6. Governance

- **ASSET-020 (MUST)** Every asset PR shows the registry diff (count + total bytes per
  class); the size deltas count against DOC-PS network/memory budgets at the release gate.
- **ASSET-021 (MUST)** Art direction consistency: new visual assets are checked against
  SPEC-ART (style guide) once it exists; before that, against the approved concept set.
- **ASSET-022 (SHOULD)** Prefer procedural/engine effects (tweens, particles from tiny
  textures, tints) over baked animation frames when equivalent quality is achievable —
  bytes are the scarcest budget.
