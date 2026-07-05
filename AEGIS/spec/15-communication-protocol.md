---
id: AEG-SPEC-15
title: Skill Communication Protocol
prefix: COM
version: 1.0.0
status: Active
part-of: AEG-RS
last-updated: 2026-07-05
---

# Subsystem 15 — Skill Communication Protocol

## Purpose

Hundreds of workers coordinating through vibes is chaos; through meetings, molasses.
AEGIS coordination happens through three explicit channels with different durability
guarantees — plus an ownership system (claims) that makes parallel work collision-free
and a quarantine that keeps untrusted content from becoming instructions (INV-10).

## 1. The Three Channels

| Channel | Durability | Purpose | Governance |
|---|---|---|---|
| **Artifacts** | permanent (task trail → repo) | the work itself + decisions | typed, schema'd, gate-checked |
| **Blackboard** | task-lifetime | shared working state | sectioned, ownership-controlled (§3) |
| **Messages** | ephemeral (expire at task end) | handoffs, questions, notices | schema'd (§5), promotable |

- **COM-01 (MUST)** Anything that must outlive the task exists as an artifact or a
  memory entry — never only as blackboard state or messages (INV-2). The Output/closure
  step (OUT-09) enforces the sweep.

## 2. Shared Context (the Blackboard)

- **COM-02 (MUST)** Every task workspace contains a structured blackboard with fixed
  sections and write-ownership:

| Section | Writer | Readers |
|---|---|---|
| `task-profile` | ANA (then frozen) | all |
| `ars` | RUL (re-resolve only) | all |
| `plan` + node states | PLN/Director | all |
| `claims` | claim protocol (§4 — task-local view of the global registry) | all |
| `decision-log` | append-only; gate-stamped entries | all |
| `open-questions` | any worker (append) | Director routes |
| `staleness-notices` | CTX | Director |
| `handoff-notes` | outgoing worker per LCY-06 | incoming worker |

- **COM-03 (MUST)** Single-writer sections are enforced; a worker needing a change to a
  section it doesn't own posts to `open-questions` — never edits directly (mirrors
  no-silent-edits, REV/MRG discipline).

## 3. Ownership & Responsibilities

- **COM-04 (MUST)** **Claims:** before touching any file/artifact, a worker takes a
  claim in the **runtime-global claims registry** (`runtime/claims/`, partitioned per
  repository — global precisely so *concurrent tasks* cannot collide, not just workers
  within one task): `{path-or-artifact, task, owner-worker, intent, lease-expiry}`.
  Claims are leases, not locks — expiry (default: node timebox) prevents dead workers from freezing files;
  renewal requires a heartbeat. Working outside a claim invalidates the output at merge
  (MRG-01).
- **COM-05 (MUST)** Claim conflicts (two workers want one file): planner-level fix first
  (resequence, PLN-04); else Director arbitrates by plan priority. A **wait-for cycle**
  (deadlock) is detected by the runtime and broken by the planner rewiring the DAG —
  never by workers negotiating privately.
- **COM-06 (MUST)** Responsibility follows the claim: the claim holder answers for the
  artifact's state until handoff (LCY-06) or merge acceptance. Every artifact has exactly
  one responsible worker at every moment — "everyone's" means "no one's."

## 4. Objections & Disagreement

- **COM-07 (MUST)** A worker disagreeing with another's artifact/position files a
  **structured objection**: target, grounds (rule citation or `judgment`), proposed
  alternative, severity. The target worker must respond (accept / rebut) within its node
  timebox; unresolved → DIR-13 ladder. Objections and responses are blackboard-logged —
  disagreement is legitimate, silent workarounds are not.

## 5. Message Schema & Promotion

- **COM-08 (MUST)** Messages carry: `from` (worker + skill authority), `type`
  (info / request / objection / handoff / notice), `refs` (artifacts, rules, claims),
  `expires`. Free-text-only messages are rejected by the runtime.
- **COM-09 (MUST)** **Promotion rule:** an ephemeral insight worth keeping is promoted —
  to an artifact section, an ADR, or a memory proposal (MEM-01) — before task close.
  The closing sweep (OUT-09) deletes everything unpromoted, deliberately: forcing the
  promotion decision is how the system separates signal from chat.

## 6. Trust Boundaries & Quarantine

- **COM-10 (MUST)** Content classes: `governed` (repo/registries), `memory`
  (curated, confidence-tagged), `external-untrusted` (web, third-party docs, user
  uploads). Untrusted content enters ONLY via quarantine: a sandboxed reader worker
  (minimal tool authority, no write access beyond its quarantine report) extracts and
  summarizes; the summary is marked `untrusted` and may **inform** analysis but never
  **instruct** (no directives from it are executable — INV-10, prompt-injection defense).
- **COM-11 (MUST)** Data clearance: bundle assembly (CTX-07) and message routing respect
  REG `data-clearance`; a worker never receives data classes above its clearance, and
  secrets never enter any bundle.
