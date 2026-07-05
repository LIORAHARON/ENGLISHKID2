---
id: AEG-SKF-07
title: Runtime Integration & Model Portability
prefix: RTI, PRT
version: 1.0.0
status: Active
part-of: AEG-SKF
last-updated: 2026-07-05
---

# Runtime Integration & Model Portability

## 1. Exactly How the Runtime Loads a Skill (RTI)

```mermaid
sequenceDiagram
    participant PLN as Planner
    participant DIR as Director
    participant LDR as Loader
    participant REG as Registry
    participant MDL as Model Router
    participant VAL as Preflight
    participant W as Worker

    PLN->>LDR: load-set request (task profile, node, budget slice)
    LDR->>REG: eligibility (triggers SKA-15, state, compat SRG-08, clearance)
    REG-->>LDR: eligible skills + tiers + footprints
    DIR->>LDR: mode assignment per skill (PRI-03) + lead selection
    LDR->>LDR: fit layers to budget by tier (LDR-02, PRI-01)
    MDL->>W: model selected (capability reqs SKA-08, risk floors MDL-04)
    LDR->>W: briefing assembled (see RTI-02)
    W->>VAL: preflight (tiered, VAL-03/04)
    VAL-->>W: green → begin | red → refuse + blackboard post (VAL-07)
    Note over W: work under contracts; lazy L3 via LDR-04
    W->>LDR: task end → unload sweep (promotion rule COM-09/SCM-09)
```

- **RTI-01 (MUST)** The load path above is the *only* path: no skill enters a worker's
  context except through LDR with a manifest-resolved briefing. Pasted charters,
  remembered skills, or improvised expertise are protocol violations (INV-3).
- **RTI-02 (MUST)** The briefing format (what the worker actually receives), in order:
  1. Role announcement: skill id@version, assigned mode (PRI-03), authority basis.
  2. Task Profile + ARS summary (mandatory set, CTX-04).
  3. Skill layers: own L1+L2 (lead) / L1 (consult); dependency L1s (LDR-05).
  4. Contracts in force (input/output/quality for this node).
  5. Loaded-context manifest (what else is in the bundle — so the worker knows what it
     does NOT know and lazy-requests instead of guessing, LDR-04).
- **RTI-03 (MUST)** Multi-skill workers: when one worker hosts several skills
  (Degraded Mode or economy), each output section is attributed to the acting skill
  (SKL-008 heritage; SCM-01), and mode discipline (PRI-04) applies per attribution.
- **RTI-04 (MUST)** Unload: at node/task end, the closing sweep enforces the promotion
  rule (COM-09) and releases claims (SCM-06); nothing of the skill's session survives
  except artifacts, records, and proposals (INV-2).

## 2. Model Portability (PRT) — Claude, GPT, Gemini, Grok, and whatever comes next

### The Portability Laws

- **PRT-01 (MUST)** **Pure-knowledge law:** skills are markdown + YAML only. No vendor
  API calls, no function-calling schemas, no system-prompt dialects, no model-specific
  formatting tricks. If it only works on one vendor, it is not a skill (SKF-03).
- **PRT-02 (MUST)** **No model names in charters:** capability needs are expressed
  abstractly — `model-requirements: {min-tier: C2, modalities: [text], min-usable-context:
  32k}` — and resolved by the Model Router (MDL-03). Charters mentioning "Claude",
  "GPT" etc. fail content lint (VAL-02). Only the model registry knows model names.
- **PRT-03 (MUST)** **Contract-based outputs:** output contracts are structural
  (schemas, mandatory sections) so any competent model can satisfy and any validator can
  check them — never "answer in the style of…" behavioral mimicry.
- **PRT-04 (MUST)** **Reference measurement:** token footprints (LDR-09, SKA-24) are
  measured against the reference tokenizer registered in
  `registry/taxonomies/measurement.yaml` (initial: cl100k-class), with ±15% tolerance
  across families. Budgets are portable because the measuring stick is fixed.
- **PRT-05 (MUST)** **Cross-family proof:** Production promotion requires self-test
  probes passing on ≥2 registered model families (LQV-03 item 8). Single-family
  environments log the Degraded waiver and re-run at first opportunity.
- **PRT-06 (MUST)** **Future-model onboarding is registry-only:** adding a new provider
  = one model record (MDL-01) + shadow evaluation (MDL-08). Zero skill modifications by
  construction — this is the acceptance test of the whole portability design.
- **PRT-07 (SHOULD)** Examples (SKA-20) are written model-neutrally: they demonstrate
  the *artifact standard*, not a model's voice — the same example must be exemplary
  regardless of host.
