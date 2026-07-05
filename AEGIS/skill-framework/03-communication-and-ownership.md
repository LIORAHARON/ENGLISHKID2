---
id: AEG-SKF-03
title: Skill-Side Communication & Ownership
prefix: SCM
version: 1.0.0
status: Active
part-of: AEG-SKF
last-updated: 2026-07-05
---

# Skill-Side Communication & Ownership

## Purpose

The runtime defines the channels (COM: artifacts, blackboard, messages; claims;
quarantine). This file defines the **skill-side etiquette**: how a skill uses those
channels correctly — requesting reviews, transferring ownership, disagreeing, and using
temporary vs shared memory — so that a hundred skills coordinate without a single
meeting.

## 1. How Skills Communicate (delta over COM)

- **SCM-01 (MUST)** A skill communicates *as itself*: every message and artifact section
  states the acting skill and its authority basis (COM-08 `from`) — "who is speaking and
  by what right" is always answerable.
- **SCM-02 (MUST)** Channel selection rule: decisions and work → artifacts; working
  state → blackboard sections it owns; questions/handoffs/objections → messages.
  Putting a decision in a message is a protocol violation (decisions must be durable,
  COM-01).

## 2. Requesting Reviews

- **SCM-03 (MUST)** A review request is a typed message (`type: request`,
  subtype `review-request`) carrying: artifact ref, requested lens(es), requested depth
  (REV-04), risk context, deadline. The Director (or plan) converts requests into
  assigned review nodes — skills request reviews; they never pick their own reviewers
  (INV-5).
- **SCM-04 (MUST)** Early-look requests (advice before completion) are `advisor`
  consultations, explicitly marked non-verdict — an early look never substitutes for the
  assigned review (no pre-laundering of approval).

## 3. Ownership & Transfer

- **SCM-05 (MUST)** Ownership follows claims (COM-04/06): the claim holder is the
  single responsible skill-worker for the artifact. Transfer is a three-step handshake:
  (1) outgoing commits checkpoint + handoff note (LCY-06: state, next steps, open
  risks); (2) incoming acknowledges by taking the claim; (3) the blackboard
  `handoff-notes` records both. No acknowledgment, no transfer — abandoned work is a
  watchdog event, not a transfer.
- **SCM-06 (MUST)** Exit handoff (deactivation, SKA-16): a skill leaving a task
  transfers or formally closes every claim it holds. Claims held by inactive skills are
  auto-expired by lease and flagged as protocol defects.

## 4. Conflict Resolution (skill duties within DIR-13)

- **SCM-07 (MUST)** Disagreement path: structured objection (COM-07) with rule citation
  or explicit `judgment` grounds → response within timebox → unresolved climbs DIR-13.
  A skill may never: silently re-edit another's artifact, comply-then-sabotage, or
  litigate in output comments. Dissent is legitimate and *recorded*; guerrilla dissent
  is demotion material.
- **SCM-08 (MUST)** Losing gracefully is a duty: once the ladder rules, the skill
  implements the ruling faithfully; its dissent lives in the record (CNC-10/11), not in
  the implementation quality.

## 5. Temporary Memory (task-lifetime)

- **SCM-09 (MUST)** A skill's scratch space is its worker context + the blackboard
  sections it owns; both die at task end (COM channels table). The promotion decision is
  mandatory at close (COM-09): promote to artifact / memory proposal — or lose it.
  Hoarding insight in ephemeral form is a defect the closing sweep makes visible.

## 6. Shared Memory (cross-task)

- **SCM-10 (MUST)** Skills read shared memory through bundles (MEM-06/07: confidence
  and age tagged — verify before relying). Skills write shared memory only through the
  curated gate (MEM-01): post-gate artifact classes auto-index; everything else is a
  memory *proposal*. No skill writes directly into `memory/` stores.
- **SCM-11 (MUST)** A skill's own accumulated wisdom (recurring lessons in its domain)
  belongs in its charter (L2/L3, anti-patterns) via a skill version bump — not scattered
  in memory entries. Memory holds *organizational* lessons; charters hold *disciplinary*
  ones. The quarterly curation pass (MEM-04) migrates misplaced entries.
