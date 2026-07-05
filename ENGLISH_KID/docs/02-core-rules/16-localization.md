---
id: DOC-CR-16
title: Localization Rules
version: 1.0.0
status: Active
authority: L1
prefixes: [L10N]
last-updated: 2026-07-05
---

# Chapter 16 — Localization

## Why this chapter exists

The product launches in `en-US`, but SCA-4 requires localization-readiness from the first
screen — because retrofitting locale support into a shipped game is a rewrite. Unusually,
our "strings" are mostly *audio*, which makes localization an asset-pipeline and pedagogy
problem, not a translation-file problem. These rules keep that door open cheaply.

## Rules

- **L10N-001 (MUST)** No user-facing string literals in code — every string flows through
  the string service by key (NAME-012), including parent-area text, from the very first build.
- **L10N-002 (MUST)** Locale is a first-class, per-profile setting: child locale (learning
  language experience) and parent locale (parent-area UI) are independent settings.
  *Why:* a Hebrew-speaking parent supervising English learning is our literal primary
  household.
- **L10N-003 (MUST)** The parent area ships RTL-ready from day one: logical CSS properties
  (`inline-start`…), direction-aware layouts, no direction-baked icons. `he-IL` for the
  parent surface is the first planned non-English locale and the standing RTL test case.
- **L10N-004 (MUST)** A VO key = a string key: every key resolves per-locale to (text,
  audio clip, optional caption timing). The audio completeness suite (TEST-008) runs per
  enabled locale.
- **L10N-005 (MUST)** Locale packs are content packs (DIR-011): strings + VO + any
  locale-variant art travel together, versioned, validated, lazy-loaded.
- **L10N-006 (MUST)** Layout tolerance: all text containers must survive ±40% string
  length and diacritics; audio-driven timing must survive VO duration variance of ±50%
  (choreography keys off markers — ANIM-012 — never hardcoded durations).
- **L10N-007 (MUST)** All numbers, dates, and plurals in parent surfaces go through
  `Intl`; no hand-rolled formatting.
- **L10N-008 (MUST)** Pseudo-locale (`en-XA` accented-expanded) builds run in the QA
  matrix to catch hardcoded strings and layout breaks before any real second locale exists.
- **L10N-009 (MUST)** Pedagogical localization is content-level, not translation-level:
  a locale defines its phoneme reference set, letter-name accent choice (e.g., /zi:/ vs
  /zɛd/), and anchor vocabulary — decided with the Curriculum Spec, recorded per locale
  pack. Translating instruction text without pedagogy review is forbidden.
- **L10N-010 (MUST)** String freeze precedes VO recording per release; post-freeze copy
  changes re-open the VO task automatically (the registries link them).
- **L10N-011 (SHOULD)** Copy tone guide per locale (warm, slow, concrete, second person)
  lives with SPEC-VO; new VO scripts are reviewed against it.
