---
id: DOC-CR-04
title: Code Quality Rules
version: 1.0.0
status: Active
authority: L1
prefixes: [CODE]
last-updated: 2026-07-05
---

# Chapter 04 — Code Quality

## Why this chapter exists

Most quality debates are taste debates in disguise. This chapter converts taste into
checkable constraints so that humans and AI produce indistinguishable, reviewable,
deletable code. The strictness level is chosen for a codebase whose main author is
stateless (AIC-2): the compiler and linter are the institutional memory.

## 1. Language Strictness

- **CODE-001 (MUST)** TypeScript `strict: true` plus `noUncheckedIndexedAccess`,
  `noImplicitOverride`, `exactOptionalPropertyTypes`. These flags never get disabled.
- **CODE-002 (MUST)** `any` is forbidden. At true boundaries (untyped third-party data)
  use `unknown` + schema validation. A justified exception carries
  `// RULE-WAIVER CODE-002: <reason> DEBT-###`.
- **CODE-003 (MUST)** No non-null assertions (`!`) outside tests; model the nullability
  or validate it.
- **CODE-004 (MUST)** All external data (content packs, save data, URL params, network)
  is schema-validated at the boundary before entering typed code. *Why:* the type system
  only protects what enters it honestly.
- **CODE-005 (MUST)** Exhaustiveness: `switch` on unions ends with a `never` check.
  Adding a variant must fail compilation everywhere it matters.
- **CODE-006 (MUST)** ESLint + Prettier with zero errors *and zero warnings* in CI.
  A warning that is acceptable forever must be reconfigured into silence deliberately —
  noisy baselines train everyone to ignore the linter.

## 2. Size & Complexity Budgets

- **CODE-007 (MUST)** File ≤ 300 lines; function ≤ 50 lines; cyclomatic complexity ≤ 10;
  parameters ≤ 4 (use an options object beyond that); nesting depth ≤ 3.
  *Why:* these are the empirical limits of reliable AI-session and reviewer comprehension.
- **CODE-008 (SHOULD)** A module’s public API ≤ 7 exports. More means the module has two jobs.

## 3. Style & Semantics

- **CODE-009 (MUST)** No magic numbers/strings: every literal with meaning becomes a named
  constant adjacent to its domain (gameplay tuning values live in the module's config, not
  inline).
- **CODE-010 (MUST)** Immutability by default: `const`, readonly types, pure functions in
  `core/`. Mutation is an engine-side optimization tool, used deliberately (PERF-005) and
  contained.
- **CODE-011 (MUST)** No commented-out code in commits. Git is the archive.
- **CODE-012 (MUST)** `TODO`/`FIXME` must carry a debt ID: `// TODO(DEBT-042): …`.
  Orphan TODOs fail the gate. *Why:* untracked intentions are where quality leaks.
- **CODE-013 (MUST)** Comments explain *why* (constraints, invariants, gotchas), never
  *what* the next line does. Public APIs of `core/`, `services/`, and `bridge/` carry
  TSDoc with examples.
- **CODE-014 (MUST)** Side effects are forbidden at module top level (except app entry
  points). Import must be free. *Why:* import-time effects break code splitting, testing,
  and predictability.
- **CODE-015 (MUST)** Async: no floating promises (`no-floating-promises` lint enforced);
  every `async` path has an owner that handles or deliberately propagates failure (ERR rules).
- **CODE-016 (MUST)** Time and randomness in `core/` come only from injected `clock`/`rng`
  services. `Date.now()`/`Math.random()` in core code fail review. *Why:* determinism is
  what makes learning logic testable and replayable.
- **CODE-017 (SHOULD)** Prefer discriminated unions + factory functions over class
  hierarchies in `core/`; prefer data-driven tables over conditional ladders.
- **CODE-018 (MUST)** Error values at layer boundaries use typed results
  (`Result<T, DomainError>` or thrown typed errors per layer policy in CR-05) —
  never sentinel values (`-1`, `null`-means-error).

## 4. Abstraction Discipline

- **CODE-019 (MUST)** Rule of three: no abstraction until the third concrete occurrence,
  unless the duplication crosses a module boundary contract. *Why:* wrong abstractions
  cost more than duplication, and AI sessions are prone to speculative generality.
- **CODE-020 (MUST)** No dead code: unexported, unreferenced, or flag-permanently-off code
  is deleted, not kept "just in case."
- **CODE-021 (SHOULD)** Write code for deletion: isolate features so removing one is a
  folder delete plus registry cleanup, not surgery.

## 5. Dependencies

- **CODE-030 (MUST)** Adding/upgrading-major/removing a runtime dependency requires an
  ADR covering: need, alternatives (including "write it ourselves"), bundle cost (measured,
  gzip), maintenance health, license, and child-privacy audit (no phone-home behavior).
- **CODE-031 (MUST)** Dev-dependencies require the same minus bundle cost, and may be
  batch-approved.
- **CODE-032 (MUST)** Lockfile committed; versions pinned; `npm audit`-equivalent runs in
  CI with `high`+ severity blocking (SEC-006).
- **CODE-033 (MUST NOT)** No dependency that requires network calls at runtime to
  third-party servers from the child surface (see PRIV rules for the few exceptions —
  there are almost none).
- **CODE-034 (SHOULD)** Prefer zero-dependency utilities for trivial needs (a 5-line
  function beats a package).

## 6. AI-Session Specifics

- **CODE-040 (MUST)** Generated code must match surrounding idiom (naming, patterns,
  comment density). "AI accent" — foreign patterns, redundant comments, defensive
  try/catch spam — fails review.
- **CODE-041 (MUST)** Never invent APIs: verify signatures against the installed version's
  types/docs. If a needed API is uncertain, check `node_modules` types or docs before use.
- **CODE-042 (MUST)** A session that touches code it doesn't understand stops and reads;
  it never "pattern-matches a fix" into unfamiliar code. Escalate per DOC-SKILL §8 when
  understanding cannot be established.
