---
id: DOC-CR-18
title: Git, Deployment & Release Rules
version: 1.0.0
status: Active
authority: L1
prefixes: [GIT, REL]
last-updated: 2026-07-05
---

# Chapter 18 — Git, Deployment & Releases

## Why this chapter exists

History is the only shared memory between stateless AI sessions, and the release process
is the last gate between our mistakes and a four-year-old's tablet. Both therefore run on
rails: a linear, legible history and a release train with mechanical criteria.

## 1. Repository & Branching (GIT)

- **GIT-001 (MUST)** The repository is initialized before any other Phase 1 work; the
  entire OS (`docs/`, `CLAUDE.md`) is version-controlled from commit one.
- **GIT-002 (MUST)** Trunk-based development: `main` is always releasable; work happens
  on short-lived branches (≤ 3 days of work) named per NAME-019, merged via PR.
- **GIT-003 (MUST NOT)** No direct commits to `main`, no force-push to `main`, no merge
  with red CI. These are repository-level protections, not customs.
- **GIT-004 (MUST)** Conventional Commits (NAME-020); each commit is one logical change
  that builds and passes tests independently. *Why:* bisectability is a debugging feature
  we pay for in advance.
- **GIT-005 (MUST)** PRs even solo: every change gets a PR with the template (task link,
  rule citations, budget deltas, self-review confession — REV rules). The PR is the
  permanent decision record attached to the diff.
- **GIT-006 (MUST)** PR size soft cap: ≤ 400 changed lines of code (generated
  files/registries excluded). Larger changes are stacked or split; "big bang" PRs need a
  pre-declared plan (DOC-FLOW §Planning).
- **GIT-007 (MUST)** Binary/heavy sources (`assets-src/`) use Git LFS from the first
  binary; `public/` shipped assets are pipeline-generated and committed only if the build
  is not reproducible in CI (prefer reproducible + uncommitted).
- **GIT-008 (MUST)** Rebase-and-merge or squash-and-merge only (linear history);
  merge commits are reserved for release tags.

## 2. CI Gates (order matters — fail fast)

- **GIT-009 (MUST)** Pipeline stages, all blocking:
  1. install (frozen lockfile) → 2. typecheck → 3. lint (zero warnings) →
  4. unit+integration (coverage floors) → 5. content validation + audio completeness →
  6. build → 7. bundle-size gates → 8. e2e (critical paths) → 9. dependency audit.
- **GIT-010 (MUST)** CI is deterministic: pinned toolchain versions, no network flake
  (retries only at the infrastructure layer, never as test policy — TEST-006).

## 3. Versioning & Releases (REL)

- **REL-001 (MUST)** App versioning `MAJOR.MINOR.PATCH`: MAJOR = save-schema or
  content-schema breaking (requires migration suite green — TEST-011); MINOR = features/
  content packs; PATCH = fixes. Every release is a signed git tag `vX.Y.Z`.
- **REL-002 (MUST)** Environments: `preview` (per-PR deploy, safe to break) → `staging`
  (release-candidate, full QA matrix runs here) → `production`. Same artifact promotes
  through all three — never rebuilt between environments.
- **REL-003 (MUST)** Release gate: DOC-QS §G7 checklist green (full QA matrix, soak test,
  budgets, privacy delta review, rollback plan named). The gate output is a short signed
  release record in `docs/releases/`.
- **REL-004 (MUST)** Deploys are atomic and instantly reversible: immutable hashed assets
  + entry-point swap (LOAD-011 makes rollback = repoint). Rollback is rehearsed, not
  theoretical: the procedure is executed on staging at least once per quarter.
- **REL-005 (MUST)** Rollback triggers (any ⇒ immediate rollback, investigate after):
  crash-free sessions < 99.5%, save-corruption events > 0, child-facing content defect
  (wrong letter/sound), P0 privacy/security finding.
- **REL-006 (MUST)** Release cadence: a train (target biweekly once in Phase 2+); the
  train leaves on time with whatever is *done* (DOD) — features never board late.
  Hotfix lane: branch from the release tag, minimal diff, PATCH bump, full gate still
  applies (only scope shrinks, never rigor).
- **REL-007 (MUST)** Two changelogs per release: developer changelog (from conventional
  commits) and a parent-facing note in plain language ("New: the letter M game").
- **REL-008 (SHOULD)** Staged rollout when infrastructure allows (percentage or
  soft-launch cohort) for MAJOR releases; MINOR/PATCH may ship 100%.
