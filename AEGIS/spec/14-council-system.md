---
id: AEG-SPEC-14
title: Dynamic Council System
prefix: CNC
version: 1.0.0
status: Active
part-of: AEG-RS
last-updated: 2026-07-05
---

# Subsystem 14 — Dynamic Council System

## Purpose

Some decisions are too consequential for one mind — human or AI. A **council** is a
temporary quorum of specialized skills convened for a specific decision, designed to
produce genuinely independent analysis (not chorus), a reasoned ruling, and a preserved
dissent. Councils are expensive and powerful; this spec bounds both.

## 1. When Councils Convene (and when they must not)

- **CNC-01 (MUST)** Convening triggers: R3 decision cores (master §3); MUST-rule waivers
  (RUL-08); cross-domain conflict unresolved at DIR-13 rung 3; reviewer deadlock (REV-06);
  spec/invariant amendments (Meta-Council, RS-01); novelty with no precedent in MEM and
  blast radius ≥ 4; pack-declared council surfaces (e.g., `proj.english-kid` educational
  efficacy questions → Educational Council).
- **CNC-02 (MUST)** Individual skills suffice — and councils MUST NOT convene — when:
  a rule or precedent settles the question (DIR-13 rungs 1–3); the decision is inside one
  skill's owned domain; risk ≤ R1. Council sprawl is audited: invocation count vs
  triggers reviewed monthly (TEL-03); unjustified councils are a governance defect.
- **CNC-03 (MUST)** Default council budget: ≤ 5% of monthly platform budget; a convening
  that would exceed it requires owner approval — deliberation is valuable, but it is not free.

## 2. Composition

- **CNC-04 (MUST)** Standing council charters live in `registry/councils/`
  (Architecture, Performance, Game Design, Educational, Art, Security, Deployment,
  Accessibility, Meta). A charter defines: mandatory seats (domain-owner skills),
  guardian seat condition (auto-seated when safety/privacy adjacent), and quorum (≥3).
- **CNC-05 (MUST)** Per-convening composition: 3–7 seats = mandatory charter seats +
  task-relevant consultants + **one outsider seat** (a competent skill from an unrelated
  domain — the fresh-eyes/red-team chair). At R2+: seats span ≥2 model families
  (decorrelation, REV-01 logic).
- **CNC-06 (MUST)** The Director chairs: frames the question, enforces protocol,
  votes **only** to break ties. The chair never authors a position paper (INV-5).

## 3. Deliberation Protocol (anti-groupthink by construction)

- **CNC-07 (MUST)** Three phases, artifacts committed at each:
  1. **Independent positions** — each seat writes its position paper in parallel,
     *without seeing others'* (blind round; briefings assembled by CTX per seat).
     Anchoring is the failure mode this kills.
  2. **Rebuttal round** — papers circulate; each seat responds to the strongest
     opposing argument (steelman obligation — responding only to weak arguments is a
     protocol violation the chair rejects).
  3. **Synthesis & vote** — the chair drafts the synthesis; seats vote.
- **CNC-08 (MUST)** Voting rules: simple majority of seats; **domain-owner veto** within
  that owner's registered domain (a majority cannot outvote the performance owner on
  what a budget number *is* — only on whether to accept its consequences); **guardian
  veto absolute** on safety/privacy (overridable only by the human owner, DIR rights
  table); ties → chair; two deadlocked rounds → human owner with the synthesis as an
  options memo.
- **CNC-09 (MUST)** Timebox: one deliberation cycle ≤ the timebox in the convening
  request (default: same working day). Councils decide; they do not become committees.

## 4. Rulings & Memory

- **CNC-10 (MUST)** Output = the **Council Memo**: question, positions (all of them),
  rebuttals digest, ruling, rationale, **dissent recorded verbatim**, follow-ups
  (amendments, debt entries). Committed to the task trail and indexed into MEM
  (decisions + rejected/ for the losing options).
- **CNC-11 (MUST)** Dissent has teeth: a recorded dissent that later proves right is
  surfaced at the retrospective and upgrades the dissenting skill's scorecard weight in
  that domain (INV-9 — the system learns *who was right*, not who was loudest).
- **CNC-12 (MUST)** Rulings bind: a council ruling has DIR-13 rung-4 authority; only a
  new council with new evidence, or the human owner, may overturn it. Re-litigating a
  ruling without new evidence is blocked by MEM-08.

```mermaid
flowchart TD
    T["Trigger (CNC-01)"] --> V{"Cheaper rung<br/>available? (CNC-02)"}
    V -- "yes" --> R["Resolve at DIR-13 rungs 1–3"]
    V -- "no" --> S["Compose seats (CNC-04/05)"]
    S --> P1["Phase 1: blind position papers"]
    P1 --> P2["Phase 2: rebuttals (steelman)"]
    P2 --> P3["Phase 3: synthesis + vote (CNC-08)"]
    P3 --> D{"decided?"}
    D -- "tie" --> C["Chair breaks tie"]
    D -- "deadlock ×2" --> H["Human owner<br/>(options memo)"]
    D -- "yes" --> M["Council Memo:<br/>ruling + dissent → MEM"]
    C --> M
    H --> M
```
