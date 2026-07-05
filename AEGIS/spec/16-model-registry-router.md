---
id: AEG-SPEC-16
title: Model Registry & Router
prefix: MDL
version: 1.0.0
status: Active
part-of: AEG-RS
last-updated: 2026-07-05
---

# Subsystem 16 — Model Registry & Router

## Purpose

Skills define **what expertise** works a task; models are **which brain** hosts it.
With 50+ available models of wildly different capability, cost, and context size, the
pairing must be an engineered decision — routed, budgeted, fallback-protected — not a
default. This is the subsystem that makes "hundreds of specialized AI workers"
economically and operationally real.

## 1. Model Registry

- **MDL-01 (MUST)** Every usable model is registered (`registry/models/`):

```yaml
model:
  id: mdl.<provider>.<name>
  capability-tier: C1|C2|C3|C4     # C1 basic … C4 frontier
  context-window: {total: , usable: }   # usable feeds CTX-03 budgets
  cost: {input-per-1M: , output-per-1M: }
  modalities: [text, vision, audio]
  strengths: [code-gen, long-context, review, structured-output]  # routing tags
  data-clearance: [public, internal, sensitive]  # what may be sent to it (provider terms!)
  status: available|degraded|retired
  fallback: mdl.<next-in-chain>
```

- **MDL-02 (MUST)** `data-clearance` on models is a legal/privacy fact (provider terms,
  training-use policies, region) maintained by the guardian's domain — routing a
  sensitive-class bundle to a non-cleared model is a zero-tolerance defect (COM-11).

## 2. Routing

- **MDL-03 (MUST)** Route inputs: task class + R-level (master §3 minimum tiers), skill
  `model-requirements` (REG), needed modalities, bundle size (must fit usable window),
  budget remaining (PLN §5), strengths match. Output: model + **fallback chain** (≥1
  alternative, different provider when available).
- **MDL-04 (MUST)** Floor rules from the risk spine: R2+ authorship ≥ C3; R3 requires C4
  in the loop (author or reviewer); R0 defaults to the cheapest capable tier — burning
  frontier tokens on typo fixes is a budget defect, not diligence.
- **MDL-05 (MUST)** Diversity duty: where REV/CNC require model-family diversity, the
  router enforces it at assignment time (REV-01, CNC-05) — the router is where
  decorrelation actually happens.
- **MDL-06 (MUST)** Failure handling: refusal, timeout, degraded output (schema-invalid
  responses ×2) → automatic failover down the chain with the incident logged (TEL-01);
  chain exhaustion → node `blocked`, Director notified. Provider outages flip registry
  `status: degraded`, and the router re-plans standing assignments.
- **MDL-07 (MUST)** Router decisions are logged with rationale (INV-4): model chosen,
  chain, constraints that bound the choice. Routing telemetry (cost, failure rates,
  quality-by-model from REV outcomes) recalibrates `strengths` tags quarterly (INV-9).
- **MDL-08 (SHOULD)** New-model onboarding runs shadow evaluation (like LCY-07 skill
  upgrades): candidate model consults non-bindingly on N tasks; scorecard vs incumbents
  decides registry entry tier.
