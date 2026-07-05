---
id: AEG-SPEC-09
title: Execution Planner
prefix: PLN
version: 1.1.0
status: Active
part-of: AEG-RS
last-updated: 2026-07-05
---

# Subsystem 09 — Execution Planner

## Purpose

The planner turns a Task Profile into an executable **stage DAG**: what runs in parallel,
what must wait, where gates sit, who works each node, and what each stage may spend.
With hundreds of workers, the plan — not heroics — is what makes concurrency safe.

## 1. Plan Anatomy

- **PLN-01 (MUST)** A plan is a DAG of typed nodes:
  `work` (skill × worker × briefing), `review`, `qa`, `gate` (approval point),
  `council`, `human-approval`, `sync` (merge point), `checkpoint` (artifact commit).
  Every edge is a typed dependency: `artifact` (needs output), `decision` (needs
  ruling), `resource` (needs claim/lease).
- **PLN-02 (MUST)** Every node declares: entry criteria, exit artifacts, budget slice
  (tokens/money/time), timebox, its watchdog policy, and — for `work` nodes — the
  **decision scope** its decision-maker owns (disjoint across concurrent nodes, PRI-05).
  Undeclared nodes don't execute.
- **PLN-03 (MUST)** The plan is itself an artifact, gate-checked per the risk spine
  (§3 master): R2 plans get Director approval; R3 plans get council review — because at
  R3 the *plan* is where the biggest mistakes live.

## 2. Parallel vs Sequential

- **PLN-04 (MUST)** Parallelize by default when nodes are domain-independent AND
  claim-disjoint (no shared files/artifacts — checked against the claims map, COM §4).
  Shared-resource nodes serialize or split by interface-first sequencing (contract node
  first, then parallel implementations against the frozen contract).
- **PLN-05 (MUST)** Speculative parallelism is allowed when cheap and reversible
  (R0/R1 branches, micro budget): e.g., two candidate approaches raced, loser discarded —
  the plan marks speculative nodes so their cost is reported honestly (INV-7).
- **PLN-06 (MUST)** Sync nodes (fan-in) always route through MRG before any gate —
  gates never evaluate unmerged parallel output.

## 3. Gates & Approval Points

- **PLN-07 (MUST)** Gate placement is derived, not artistic: after planning (plan gate),
  after merge+QA (quality gate), before irreversible/externally-visible actions
  (approval gate), before memory writeback (curation gate). Risk level sets who holds
  each gate (§3 master).
- **PLN-08 (MUST)** A failed gate returns work with named defects (DIR-07) to a specific
  node — never "back to start"; the DAG makes partial rework cheap and honest.

## 4. Example — R2 feature, two domains

```mermaid
flowchart LR
    A["checkpoint:<br/>plan approved"] --> B["work: contract node<br/>(bridge/schema change)"]
    B --> C["work: frontend slice<br/>(skl.web-frontend)"]
    B --> D["work: backend slice<br/>(skl.backend)"]
    C --> E["sync: MRG"]
    D --> E
    E --> F["qa: QAE auto-suite"]
    F --> G["review ×2<br/>(diverse families)"]
    G --> H{"gate: Director<br/>approval"}
    H -- "defects" --> C
    H -- "pass" --> I["OUT: deliverable"]
    I --> J["checkpoint: memory<br/>writeback (curated)"]
```

## 5. Budget Governor

- **PLN-09 (MUST)** Every task receives a budget envelope at planning, from class ×
  priority (defaults in `registry/taxonomies/budgets.yaml`): tokens, money, wall-clock.
  The planner allocates it across nodes; execution meters actuals per node (TEL-01).
- **PLN-10 (MUST)** Thresholds: 80% consumption → warning to Director with
  burn-vs-progress analysis; 100% → hard stop of new node starts; continuing requires
  Director +≤20% (logged) or owner beyond that (DIR rights). Runaway multi-agent burn is
  a *designed-against* failure mode, not an accident we tolerate.
- **PLN-11 (MUST)** Replanning triggers: scope discovery (new domains/paths → RUL-07),
  gate failure ×2 on the same node, budget breach, claim deadlock (COM §4), watchdog
  reassignment. Replans version the plan artifact (plan-v2 links v1 + delta rationale).

## 6. Scheduling & Watchdogs

- **PLN-12 (MUST)** Node scheduling respects: priority preemption (P0 first, DIR-12),
  claim availability, human-gate asynchrony — nodes not dependent on a pending human
  approval proceed; the DAG parks only the dependent subtree (human latency must never
  stall unrelated branches).
- **PLN-13 (MUST)** Watchdogs per node: timebox expiry or silence beyond heartbeat →
  checkpoint whatever exists, mark `blocked/stalled`, notify Director for reassignment
  (LCY-06 makes this safe). Stall telemetry feeds skill scorecards.
- **PLN-14 (SHOULD)** Plans SHOULD keep ≥ 20% budget headroom unallocated at start —
  discovered work is normal; a plan with zero slack is a plan that lies.

## 7. Expedited Lane (incidents)

- **PLN-15 (MUST)** Production incidents and security events plan a compressed DAG:
  mitigate first (smallest reversible action), QAE smoke + one independent review before
  any production-visible change, guardian auto-seated for security/privacy incidents.
  Rigor is deferred, never waived: full review + escape analysis (MEM lessons) within
  72h of mitigation, and the compressed path is flagged as such in the task record —
  INV-1 still holds, because the risk of *not acting* is part of the risk computed.
