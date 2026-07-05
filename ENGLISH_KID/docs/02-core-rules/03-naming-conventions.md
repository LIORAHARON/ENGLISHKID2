---
id: DOC-CR-03
title: Naming Conventions
version: 1.0.0
status: Active
authority: L1
prefixes: [NAME]
last-updated: 2026-07-05
---

# Chapter 03 — Naming Conventions

## Why this chapter exists

Names are the API of the codebase to human and AI readers. Consistent naming lets a
session predict an identifier it has never seen, grep with confidence, and generate code
that looks native. Every naming argument this chapter pre-decides is a review cycle saved.

## 1. Code Identifiers

- **NAME-001 (MUST)** Files: `kebab-case.ts` — except React components (`PascalCase.tsx`)
  and Phaser scene classes (`PascalCaseScene.ts`).
- **NAME-002 (MUST)** Types/interfaces/enums/classes: `PascalCase`. No `I` prefix, no
  `Type` suffix. Enum members: `PascalCase`.
- **NAME-003 (MUST)** Variables/functions: `camelCase`. Functions start with a verb
  (`loadPack`, `evaluateAttempt`); values are nouns.
- **NAME-004 (MUST)** Booleans read as predicates: `is…`, `has…`, `can…`, `should…`.
- **NAME-005 (MUST)** Module-level constants: `SCREAMING_SNAKE_CASE`; config objects that
  are conceptually constant: `camelCase` frozen objects are acceptable.
- **NAME-006 (MUST)** Suffix conventions (mandatory, greppable):
  `…Scene` (Phaser scene), `…System` (runtime system), `…Service` (port interface),
  `…Adapter` (port implementation), `…Store` (state store), `…Schema` (validation schema),
  `…Manifest` (asset/content manifest).
- **NAME-007 (MUST)** React: components `PascalCase`, hooks `useCamelCase`, props types
  `<Component>Props`.
- **NAME-008 (MUST)** No abbreviations except the approved glossary:
  `id`, `ui`, `fx`, `vo` (voice-over), `sfx`, `bgm`, `a11y`, `i18n`, `l10n`, `rng`, `pos`,
  `min`/`max`, `config`. Additions require a rulebook amendment. *Why:* AI sessions can't
  disambiguate ad-hoc abbreviations; greps miss them.
- **NAME-009 (MUST)** Generic names (`data`, `info`, `manager`, `util`, `helper`, `misc`,
  `temp`) are forbidden as file or exported-symbol names. Name the concept, not the shape.

## 2. Events, IDs, Keys

- **NAME-010 (MUST)** Bridge/game events: `scope:subject-verb(-qualifier)` kebab-case —
  `game:activity-completed`, `app:profile-selected`, `core:mastery-advanced`. Scope is the
  emitting layer.
- **NAME-011 (MUST)** Content IDs: dot-namespaced, globally unique, lowercase:
  `letter.a`, `minigame.balloon-pop`, `pack.letters-core`, `word.apple`. IDs are permanent
  (ARCH-018); renaming means new ID + deprecation entry.
- **NAME-012 (MUST)** String/VO keys: `area.screen.element.purpose` —
  `game.balloon-pop.intro.instruction`. The same key indexes the text string and the VO
  clip per locale (L10N-004).
- **NAME-013 (MUST)** Analytics events: `snake_case` verb-phrases, past tense, registered
  in SPEC-EVENTS: `activity_completed`, `letter_mastered` (DATA-002).
- **NAME-014 (MUST)** Feature flags: `ff_<area>_<feature>` (`ff_speech_letter_echo`).
- **NAME-015 (MUST)** CSS (shell): design tokens as `--kid-*` custom properties; classes
  follow the shell framework convention chosen in ADR-002; no one-off magic class names.

## 3. Asset Files

- **NAME-016 (MUST)** Asset filename grammar:
  `{type}_{subject}_{variant}_{state}@{scale}.{ext}` with type ∈
  `spr` (sprite), `atlas`, `bg`, `ui`, `icon`, `vo`, `sfx`, `bgm`, `font`, `lottie`.
  Examples: `spr_guide-fox_happy_idle@2x.webp`, `vo_letter-a_name_en-US.m4a`,
  `sfx_pop_soft.m4a`. *Why:* filenames must be machine-sortable and self-describing for a
  pipeline handling thousands of assets.
- **NAME-017 (MUST)** Locale-bearing assets embed the BCP-47 tag (`en-US`) as the final
  variant segment before the extension.
- **NAME-018 (MUST)** Atlas names state their scope: `atlas_<scene-or-module>_<n>.webp`
  — atlases are grouped by usage, not by asset type (ASSET-010).

## 4. Git & Process Names

- **NAME-019 (MUST)** Branches: `feat/<task-id>-slug`, `fix/…`, `content/…`, `chore/…`,
  `docs/…`, `hotfix/…`.
- **NAME-020 (MUST)** Commits: Conventional Commits (`feat:`, `fix:`, `perf:`, `content:`,
  `docs:`, `test:`, `chore:`, `refactor:`) with scope where useful:
  `feat(balloon-pop): add lowercase mode`.
- **NAME-021 (MUST)** Rule/document citations in PRs use canonical IDs (`ARCH-004`,
  `DOC-QS §G4`).
- **NAME-022 (SHOULD)** Task artifacts (briefs, plans) are named
  `<task-id>-<stage>-<slug>.md` inside the task's docs folder (DOC-FLOW §5).
