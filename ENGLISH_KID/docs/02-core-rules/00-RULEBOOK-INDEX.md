---
id: DOC-CR-00
title: Core Rulebook — Index & Rule System
version: 1.0.0
status: Active
authority: L1
owner: Technical Director
last-updated: 2026-07-05
---

# Core Rulebook — Index & Rule System

## Why this document exists

Rules only work if they are findable, citable, and enforceable. This chapter defines how
rules are written, numbered, weighted, and waived — so that "follow the rules" is a
mechanical act, not an interpretive one.

## 1. Rule Anatomy

Every rule has:

- **ID** — `PREFIX-NNN` (e.g., `ARCH-004`). IDs are permanent; deleted rules leave a
  tombstone (`ARCH-004 — RETIRED v2.1.0, superseded by ARCH-019`) so old citations never dangle.
- **Weight** — RFC-2119 style:
  - `MUST` / `MUST NOT` — violation blocks merge/release. Waivable only via §3.
  - `SHOULD` / `SHOULD NOT` — deviation allowed with written justification in the PR.
  - `MAY` — sanctioned option, no justification needed.
- **Rationale** — a short *why*, inline or at section level. A rule whose why is lost
  becomes cargo cult and must be re-justified or retired.

## 2. Chapter Map & Load Guidance

Chapters are split so an AI session loads only what a task needs (context is a budget too):

| Chapter | Load when the task touches… |
|---|---|
| 01 Architecture & Platform | module boundaries, new systems, cross-layer communication, platform/browser questions |
| 02 Folder Structure | creating files/folders, moving code |
| 03 Naming | any new identifier, file, event, asset, branch |
| 04 Code Quality | any code (always for implementation tasks) |
| 05 Errors & Logging | error paths, async code, diagnostics |
| 06 Testing | any code (always), test infrastructure |
| 07 Performance Rules | game loop, rendering, anything with a budget |
| 08 Assets | any image/audio/font/atlas work |
| 09 Animation | tweens, transitions, character/UI motion |
| 10 Memory | scene lifecycles, pooling, long-session behavior |
| 11 Loading & Offline | bundles, code splitting, service worker, PWA |
| 12 State & Scenes | save data, profiles, scene lifecycle, sprites |
| 13 Audio & Speech | any sound, VO, microphone feature |
| 14 Security & Privacy | dependencies, data, links, anything parent/child boundary |
| 15 Accessibility | any child-facing UI (always for UI tasks) |
| 16 Localization | strings, VO keys, locale behavior |
| 17 Analytics | events, metrics, telemetry |
| 18 Git & Release | branches, commits, deploys |
| 19 Documentation | docs, ADRs, registries |
| 20 Technical Debt | TODOs, waivers, refactors |
| 21 Quality Gates | every task at review/delivery time |

## 3. Waiver Protocol

1. Waivers apply to `MUST` rules only under demonstrated necessity; Constitutional
   invariants are never waivable.
2. A waiver is requested in the PR: rule ID, reason, blast radius, expiry date (≤ 90 days).
3. Approved waivers are logged in `DEBT.md` as debt items with the expiry as due date.
4. An expired waiver is a release-blocking defect.

## 4. Rule Change Process

Rules change via the amendment process (DOC-CONST §15). An AI session that finds two rules
in conflict must: (a) obey the higher-precedence or more specific rule, (b) file an
amendment proposal in the same delivery.
