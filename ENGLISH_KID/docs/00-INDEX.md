---
id: DOC-INDEX
title: Project Operating System — Master Index
version: 1.0.0
status: Active
authority: Meta (describes the OS itself)
owner: Technical Director
last-updated: 2026-07-05
---

# Project Operating System — Master Index

## Why this document exists

A documentation system without a map decays into folklore. This index is the **single
registry** of every governing document: its identity, authority level, status, and when
to read it. If a document is not registered here, it does not govern anything.

---

## 1. Document Registry

| ID | Document | Authority | Status | Purpose |
|----|----------|-----------|--------|---------|
| DOC-INDEX | `00-INDEX.md` | Meta | Active | Map of the OS |
| DOC-CONST | `01-CONSTITUTION.md` | **L0** | Active | Values, philosophies, invariants, amendment process |
| DOC-CR-00…21 | `02-core-rules/` (22 files) | **L1** | Active | The engineering rulebook (all MUST/SHOULD rules) |
| DOC-SKILL | `03-SKILL-ARCHITECTURE.md` | L1 (governs L4) | Active | How expertise units (skills) are structured, prioritized, versioned |
| DOC-FLOW | `04-DEVELOPMENT-WORKFLOW.md` | **L3** | Active | The mandatory lifecycle of every task, idea → maintenance |
| DOC-QS | `05-QUALITY-STANDARDS.md` | **L2** | Active | Measurable quality gates; what "complete" means |
| DOC-PS | `06-PERFORMANCE-STANDARDS.md` | **L2** | Active | Device tiers, numeric budgets, measurement protocol |
| DOC-GLOSS | `GLOSSARY.md` | Meta | Active | Canonical project vocabulary (DOCS-007) |
| DOC-TPL | `templates/` (8 files) | L3 (supports DOC-FLOW) | Active | Mandatory artifact templates |
| SKILL-REG | `skills/REGISTRY.md` | L4 registry | Active | Authoritative skill list (currently zero skills) |

## 2. Rulebook Chapters (DOC-CR)

| # | Chapter | Rule prefixes |
|---|---------|---------------|
| 00 | Rulebook Index & Rule System | — |
| 01 | Architecture & Platform | `ARCH`, `PLAT` |
| 02 | Folder Structure | `DIR` |
| 03 | Naming Conventions | `NAME` |
| 04 | Code Quality | `CODE` |
| 05 | Error Handling & Logging | `ERR`, `LOG` |
| 06 | Testing | `TEST` |
| 07 | Performance Rules | `PERF` |
| 08 | Asset Rules | `ASSET` |
| 09 | Animation Rules | `ANIM` |
| 10 | Memory Management | `MEM` |
| 11 | Loading, Bundling & Offline | `LOAD`, `OFF` |
| 12 | State, Scenes & Sprites | `STATE`, `SCENE`, `SPRITE` |
| 13 | Audio & Speech Recognition | `AUDIO`, `SPEECH` |
| 14 | Security & Privacy | `SEC`, `PRIV` |
| 15 | Accessibility | `A11Y` |
| 16 | Localization | `L10N` |
| 17 | Analytics & Telemetry | `DATA` |
| 18 | Git, Deployment & Releases | `GIT`, `REL` |
| 19 | Documentation Rules | `DOCS` |
| 20 | Technical Debt | `DEBT` |
| 21 | Quality Gates, Reviews, DoR/DoD | `GATE`, `DOR`, `DOD`, `REV` |

## 3. Reading Protocol by Task Type

| Task type | Mandatory reading (beyond CLAUDE.md + Constitution) |
|-----------|------------------------------------------------------|
| New mini-game | DOC-FLOW; CR-01, 02, 03, 07, 08, 09, 12, 13, 15; DOC-QS; DOC-PS |
| New letter/content pack | DOC-FLOW; CR-08, 13, 16, 21; content schema spec |
| Bug fix | DOC-FLOW §XS/S lane; CR-04, 05, 06, 21 |
| Performance work | DOC-PS; CR-07, 08, 10, 11 |
| Anything touching data/analytics | CR-14, 17 — **plus privacy checklist, no exceptions** |
| Release | CR-18, 21; DOC-QS §Release Gate |
| New skill authoring | DOC-SKILL (entire) |
| Docs/OS changes | DOC-CONST §15 (amendments); CR-19 |

## 4. Planned Documents (registered, not yet authored)

These are created during Phase 1+ via the workflow; they inherit this OS:

| Planned ID | Document | Trigger to author |
|------------|----------|-------------------|
| SPEC-CURRICULUM | Curriculum Scope & Sequence (26 letters, mastery model) | Before first learning feature |
| SPEC-CONTENT | Content Pack Schema Spec (JSON schemas, validation) | Before first content pack |
| SPEC-GMC | Game Module Contract (mini-game plugin interface) | Before second mini-game |
| SPEC-VO | Voice-Over Style & Recording Guide | Before first VO batch |
| SPEC-ART | Art Style Guide & Character Bible | Before first art batch |
| SPEC-EVENTS | Analytics Event Registry | Before first telemetry event |
| SPEC-DEVICES | Device Lab / Support Matrix (living list) | Before first QA pass |
| ADR-001…006 | Stack ADRs (engine, shell, storage, hosting, analytics, toolchain) — **drafted, status Proposed** | Owner ratification required before first code |
| DEBT.md | Technical Debt Registry | On first waiver/TODO |

## 5. OS Versioning

- The OS as a whole carries a version (currently **1.0.0**); each document carries its own.
- Any change to L0–L3 documents follows the amendment process in DOC-CONST §15 and bumps
  versions per semver: clarification = patch, new rule = minor, changed/removed rule = major.
- Every document ends with a changelog section once it has been amended at least once.
