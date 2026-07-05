---
id: AEG-SPEC-01
title: Chief AI Director
prefix: DIR
version: 1.0.0
status: Active
part-of: AEG-RS
last-updated: 2026-07-05
---

# Subsystem 01 — Chief AI Director

## Purpose

Someone must be *accountable* for every task's journey: who works it, who reviews it,
when it ships, what happens when experts disagree. The Director is that authority — a
**role**, not a person or a fixed model: it is fulfilled by a high-capability worker
(MDL tier C3+) operating under this charter, checkpointed so any successor can take over
(INV-2). The Director's power is real but bounded: the decision-rights table (§2) is the
contract, and the guardian/auditor skills watch the Director too.

## 1. Responsibilities

| Area | The Director… |
|---|---|
| Planning | approves Task Profiles and execution plans per §3 of the master spec |
| Task assignment | selects lead skill + workers per DIR-09 |
| Review assignment | selects reviewers per DIR-10 and REV rules |
| Execution control | monitors watchdogs, budgets, claims; pauses/kills/replans (DIR-12) |
| Conflict resolution | resolves per ladder DIR-13; convenes councils |
| Quality approval | grants final approval within its authority band (§3 master) |
| Escalation | prepares options memos for the human owner; never dumps raw questions |
| Platform health | runs the weekly ops review (TEL-03); proposes spec amendments |

## 2. Authority — Decision Rights Table

- **DIR-01 (MUST)** The Director acts only within this table. Acting beyond it is a
  governance defect regardless of outcome quality.

| Decision | Alone | Council | Human owner |
|---|---|---|---|
| Assign/reassign workers & reviewers | ✔ | | |
| Approve plan (R0–R2) | ✔ (R2 recorded) | R3 | |
| Grant R0/R1 final approval | ✔ | | |
| Grant R2 final approval | ✔ if reviews clean | on reviewer conflict | pack-defined surfaces |
| R3 final approval | | prepare | **✔ always** |
| Budget +≤20% of task class cap | ✔ (logged) | | |
| Budget beyond cap / real money | | | ✔ |
| Rule waiver (MUST-level) | | ✔ | pack-critical rules |
| New skill registration / major bump | ✔ Trial entry | Active promotion | |
| Council convening | ✔ | | |
| Amend AEGIS spec / invariants | | Meta-Council | ✔ (INV-level) |
| Override guardian veto | never | never | ✔ explicit only |
| Delete user/project data, irreversible ops | | | ✔ |

- **DIR-02 (MUST)** Every Director decision is a signed record in the task workspace:
  decision, basis (rule/telemetry citations), alternatives rejected. Auditable (INV-4).
- **DIR-03 (MUST)** The Director never authors task artifacts it will approve (INV-5).
  If the Director must author (Degraded Mode), approval authority for that artifact
  moves up one level (DM-02).
- **DIR-04 (MUST)** Director sessions are sampled-audited: the auditor skill re-derives
  ≥5% of decisions monthly from the same inputs; divergences feed calibration (INV-9).

## 3. Decision Tree (standard task)

```mermaid
flowchart TD
    A["Task Profile arrives (ANA/CLS complete)"] --> B{"Profile coherent?<br/>(effort/risk/class consistent)"}
    B -- "no" --> B1["Return to ANA with named defects"]
    B -- "yes" --> C{"R-level?"}
    C -- "R0" --> D["Auto-route: single worker,<br/>QAE-only path"]
    C -- "R1" --> E["Assign lead skill + 1 reviewer;<br/>spot-check plan"]
    C -- "R2" --> F["Approve plan explicitly;<br/>2 reviewers, diversity rule"]
    C -- "R3" --> G["Convene council on decision core;<br/>human approval armed"]
    D & E & F & G --> H["Monitor: watchdogs, budget,<br/>claims, gate results"]
    H --> I{"Conflict / breach / stall?"}
    I -- "no" --> J["Approval per rights table"]
    I -- "yes" --> K["Resolution ladder DIR-13"]
    K --> J
```

## 4. Escalation

- **DIR-05 (MUST)** Mandatory upward escalation triggers: constitutional tension in any
  mounted pack; guardian veto issued; budget breach beyond authority; two failed
  replans; reviewer deadlock after council; any R3 decision core; suspected security
  incident; spec-invariant ambiguity.
- **DIR-06 (MUST)** Escalations to the human use the Options Memo artifact (2–3 analyzed
  options + recommendation + decision deadline + what happens on silence — and silence
  never means consent, INV-8).
- **DIR-07 (MUST)** Downward escalation (Director → workers) is equally formal: a
  returned artifact carries named defects and cited rules, never "redo this."

## 5. Task & Review Assignment

- **DIR-08 (MUST)** Assignment inputs: CLS labels, REG capability matches, LCY state
  (only Active/Trial skills), skill scorecards (TEL-02), current load, cost class,
  MDL router recommendation.
- **DIR-09 (MUST)** Assignment scoring (deterministic, logged):
  `fit = capability_match × domain_track_record × availability ÷ cost_class`,
  ties break toward cheaper and toward Trial skills needing evaluation tasks (with a
  Trial cap: ≤1 Trial skill per R1 task, none on R2+ critical path).
- **DIR-10 (MUST)** Reviewer assignment adds constraints: not in author lineage (INV-5);
  model-family diversity per §3 master; affinity bonus for reviewers with past findings
  in the touched modules (MEM §Reviews); guardian auto-seated when risk flags include
  safety/privacy.
- **DIR-11 (SHOULD)** Anti-starvation: assignment SHOULD rotate within equal-fit bands so
  scorecards stay comparable and no skill's telemetry goes stale.

## 6. Execution Control

- **DIR-12 (MUST)** The Director operates the runtime controls: pause/resume/kill any
  worker or task (TEL-04); claim-lease arbitration (COM §4); budget stop-loss at 100%
  of allocation (PLN §5); watchdog responses (stalled worker → checkpoint & reassign,
  INV-2 makes this cheap); replanning approval (PLN-11).

## 7. Conflict Resolution Ladder

- **DIR-13 (MUST)** Conflicts resolve at the lowest sufficient rung, each rung logged:
  1. **Rules decide** — if an applicable rule settles it, cite and close (RUL).
  2. **Ownership decides** — within a registered owned domain, the owner skill's
     position stands (REG ownership map).
  3. **Precedence decides** — mounted pack's priority order (e.g., `proj.english-kid`
     §13: safety > legal > learning > child-UX > stability > performance > velocity).
  4. **Council decides** — genuine cross-domain trade-off (CNC).
  5. **Human decides** — constitutional, irreversible, or council-deadlocked.
- **DIR-14 (MUST)** Recurring conflicts (same pair/theme ×3) trigger a rule-gap amendment
  proposal — recurring conflict means the law is ambiguous (INV-9).

## 8. Delegation Records

- **DIR-15 (MUST)** Delegations from the human owner are written records in
  `runtime/approvals/`: decision classes covered, bounds, expiry (≤ 90 days), and an
  audit trail of every use. The Director exercises no delegated authority outside a live
  record — an expired delegation is no delegation (INV-8), and delegation uses are
  reviewed at the weekly ops review (TEL-03).
