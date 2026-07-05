---
id: AEG-SKF-06
title: Skill Generator & Validation System
prefix: GEN, VAL
version: 1.0.0
status: Active
part-of: AEG-SKF
last-updated: 2026-07-05
---

# Skill Generator & Validation System

## 1. The Generator (GEN) — automatic skill creation with guaranteed consistency

### Purpose

At 100+ skills, hand-crafting each one invites structural drift. The generator is the
consistency machine: it instantiates archetype templates into Draft skills — and it is
deliberately *powerless* beyond structure: it can never grant authority, skip lifecycle,
or invent expertise evidence.

### Pipeline

```mermaid
flowchart TD
    A["Gap evidence<br/>(LCY-01: tasks that lacked expertise)"] --> B["Director grants<br/>domains + archetype choice"]
    B --> C["Parameterization<br/>(category, capabilities, triggers, tier)"]
    C --> D["Generator worker fills template<br/>(pinned template@version)"]
    D --> E["Static validation (VAL §1)"]
    E -- "fail" --> D
    E -- "pass" --> F["Overlap scan vs registry (GEN-06)"]
    F -- "collision" --> B
    F -- "clean" --> G["Self-test authored<br/>(mandatory probe classes)"]
    G --> H["Registry entry: Draft<br/>provenance: generator@version"]
    H --> I["Normal lifecycle: Draft → Experimental → Production<br/>(NO generator shortcut — LQV gates apply in full)"]
```

### Rules

- **GEN-01 (MUST)** Input floor: the generator runs only on (a) gap evidence per LCY-01
  and (b) an explicit Director domain grant. "Generate me a skill for X" without both is
  refused — the generator creates structure, never justification.
- **GEN-02 (MUST)** Template fidelity: output is a complete instantiation of the pinned
  archetype — every placeholder resolved, no sections added or removed. Structural
  novelty requires a template change (SKF-12 path), not a creative instance.
- **GEN-03 (MUST)** The generator MUST NOT: grant owned domains (Director's right),
  set tier `critical` (PRI-02), fabricate examples from imagination where task evidence
  exists (real task outputs, redacted, are the preferred example source), or advance
  lifecycle state.
- **GEN-04 (MUST)** Provenance: generated records carry `provenance: generator@version +
  parameters` (INV-4); generator version bumps follow tool review (`meta` class).
- **GEN-05 (MUST)** Human/Director review of the generated Draft is mandatory before
  Experimental — generation replaces typing, never judgment (Invariant 8 spirit of the
  reference pack, platform-wide).
- **GEN-06 (MUST)** Overlap scan: generated capabilities/domains/triggers are compared
  against all registered skills; similarity above threshold (initial: any shared owned
  domain, or >60% capability-verb overlap) halts generation → Director resolves (merge
  into existing skill vs split domains) — the generator must not breed twins.
- **GEN-07 (MUST)** Consistency guarantee summary: same template version + same
  parameters ⇒ structurally identical skill. All variation lives in parameters and
  knowledge content, never in structure.
- **GEN-08 (MUST)** **Locked vs default fields:** archetype templates mark each
  pre-filled field `locked` (invariant of the archetype — e.g., guardian's `critical`
  tier, reviewer's exclusion from `decision-maker` on reviewed work) or `default`
  (changeable at instantiation within schema bounds). "Tighten-only" applies to
  constraints; tiers and modes are not constraints, so they are governed by this
  lock/default marking instead. The validator rejects instances that alter locked fields.

## 2. The Validation System (VAL) — every skill validates before execution

### Moment 1 — Registration-time (static, registry CI)

- **VAL-01 (MUST)** Schema validity (manifest + extensions, SRG), anatomy completeness
  (21 parts, SKA), coherence rules (SKA-22..25), footprint honesty (±15%, PRT-04),
  compat fields present (SRG-09), dependency acyclicity, ownership uniqueness (REG-02),
  template pin validity (SKF-09/12).
- **VAL-02 (MUST)** Content lint: banned vocabulary (adjectival capabilities, REG-04),
  empty negative space (SKF-06), model names in charters (PRT-02), uncited authority
  claims (SKF-10).

### Moment 2 — Pre-execution preflight (every briefing)

- **VAL-03 (MUST)** Before a briefed worker begins, it runs the skill's preflight:
  1. Input contract satisfied (SKA-09)? Missing fields → refuse with the named gaps.
  2. Compatibility live (SRG-08)? Version pins recorded (LDR-06)?
  3. Required tools/clearances present (SKA-06, COM-11)?
  4. Loaded layers match the plan's footprint allocation (LDR-02)?
  5. Probe smoke (subset of self-test) green?
- **VAL-04 (MUST)** Preflight is tiered by risk (INV-1): `smoke` (checks 1–3) for
  R0/R1; `full` (all five, including probe smoke) for R2/R3 and for a skill's first
  assignment after any version change. The tier default lives in the manifest
  (`preflight.level-default`); the plan may only raise it.
- **VAL-05 (MUST)** Probes assert **properties**, never exact strings: output schema
  conformance, mandatory section presence, refusal on deficient briefing, escalation on
  trigger conditions. Hosts are non-deterministic; contracts are not.
- **VAL-06 (MUST)** Mandatory probe classes in every `self-test.yaml`:
  - **happy** — realistic briefing → contract-conformant output;
  - **refusal** — deficient briefing → loud, named-gap refusal (REG-03);
  - **escalation** — trigger condition → correct DIR-13 destination (SKA-23).
- **VAL-07 (MUST)** Preflight failure = the worker does not start; the failure posts to
  the blackboard with named causes; the Director reroutes (different skill version,
  different skill, or plan fix). Limping past preflight is a zero-tolerance defect
  (SKF-07, QAE-07 spirit).
