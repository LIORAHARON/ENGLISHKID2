---
id: DOC-CR-19
title: Documentation Rules
version: 1.0.1
status: Active
authority: L1
prefixes: [DOCS]
last-updated: 2026-07-05
---

# Chapter 19 — Documentation Rules

## Why this chapter exists

In an AI-operated codebase, documentation is not a courtesy — it is the *runtime memory*
of the organization (AIC-2). Every session boots from documents. Therefore docs are
engineered like code: owned, versioned, tested for staleness, and updated in the same
change that invalidates them.

## 1. General Documentation (DOCS)

- **DOCS-001 (MUST)** Docs-with-code: a PR that changes behavior, structure, budgets, or
  process updates every affected document *in the same PR*. "Docs later" is a gate failure
  (MAI-1).
- **DOCS-002 (MUST)** Every governing document carries front-matter (id, version, status,
  authority, owner, last-updated) and is registered in DOC-INDEX. Unregistered documents
  govern nothing (DOC-INDEX §1).
- **DOCS-003 (MUST)** Registries are single sources of truth and are generated-or-validated,
  never hand-maintained prose: Asset Registry (ASSET-002), Event Registry (DATA-002),
  Content/String/VO registries (L10N), the bridge event registry (ARCH-011), the Skill
  Registry (SKILL-REG). Prose may *explain* a registry; it may never *duplicate* it.
- **DOCS-004 (MUST)** Module READMEs (DIR-009): purpose, boundaries (what must not go
  here), owner domain — three lines minimum, one screen maximum.
- **DOCS-005 (MUST)** Public APIs of `core/`, `services/`, `bridge/` carry TSDoc: purpose,
  params, failure modes, one example (CODE-013).
- **DOCS-006 (MUST)** Diagrams are text-based (Mermaid) and live next to the doc that
  needs them. *Why:* diffable diagrams get reviewed; binary diagrams rot.
- **DOCS-007 (MUST)** The Glossary (`docs/GLOSSARY.md`, DOC-GLOSS) defines project
  vocabulary — mastery states, activity, pack, module, tier. New ambiguous terms are added
  in the PR that introduces them; governing documents use glossary terms exclusively.
- **DOCS-008 (MUST)** Quarterly staleness audit (MAI-4): every Active document's owner
  confirms accuracy or files amendments; documents failing audit twice are demoted to
  `status: Suspect` and must not be relied upon until repaired.
- **DOCS-009 (SHOULD)** Writing standard: short sections, tables over prose for facts,
  rationale ("why") mandatory for every rule/decision, no marketing language anywhere in
  engineering docs.

## 2. Architecture Decision Records

> Note: `ADR-###` always denotes a *decision document* in `docs/adr/` (DIR-012).
> The rules governing ADRs are `DOCS-010…013` below — the prefix collision was removed
> in v1.0.1 so citations are unambiguous.

- **DOCS-010 (MUST)** An ADR is required for: stack choices, new dependencies (CODE-030),
  new layers/chunks (ARCH-016, LOAD-001), budget changes (PER-3), data-flow changes
  (PRIV-007 companion), schema-breaking changes, and any decision a future contributor
  would ask "why on earth…" about (MAI-2).
- **DOCS-011 (MUST)** ADR format (template: `docs/adr/ADR-000-template.md`): Context →
  Options considered (≥ 2, with real trade-offs) → Decision → Consequences (including
  what gets harder) → Status. One decision per ADR.
- **DOCS-012 (MUST)** ADRs are immutable once `Accepted`; changing course = a new ADR that
  `Supersedes` the old one (DIR-012). History of thought is preserved.
- **DOCS-013 (MUST)** ADRs are cited by ID in the PRs that implement them and in the rules
  they modify.

---

*Changelog: v1.0.1 (2026-07-05) — ADR rule prefix renamed to DOCS-010…013 to remove
collision with ADR document numbering; DOCS-003/DOCS-011 updated to reference the now-
existing Skill Registry and ADR template.*
