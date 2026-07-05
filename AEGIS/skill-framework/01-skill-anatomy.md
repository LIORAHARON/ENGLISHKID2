---
id: AEG-SKF-01
title: Skill Anatomy — the Skill Specification
prefix: SKA
version: 1.0.0
status: Active
part-of: AEG-SKF
last-updated: 2026-07-05
---

# Skill Anatomy — the 21-Part Specification

## Purpose

This file defines what a skill physically and semantically **is**. Every skill package
contains the same parts in the same places, so that workers, the loader, the validator,
and reviewers never guess where truth lives.

## 1. Canonical Package Layout

```
registry/skills/<skill-id>/
├── manifest.yaml        ← machine identity & contracts index (REG schema + SRG extensions)
├── charter.md           ← L1 + L2 knowledge (LDR-08 layers, marked sections)
├── deep/                ← L3 knowledge, one file per named section (loaded on demand)
│   ├── examples.md      ← worked examples (SKA §22)
│   └── antipatterns.md  ← named failure modes (SKA §23)
├── contracts/           ← JSON-schema / structured specs for I/O artifact types
├── self-test.yaml       ← validation probes (VAL §3)
└── CHANGELOG.md         ← per-version history (LQV §4)
```

```mermaid
classDiagram
    class SkillPackage {
      +id: skl.category.name
      +template: archetype@version
    }
    class Manifest { +identity +authority +contracts-index +activation +preflight }
    class Charter { +L1 identity-card +L2 working-knowledge }
    class DeepKnowledge { +L3 sections +examples +antipatterns }
    class Contracts { +input +output +quality +review +performance +documentation }
    class SelfTest { +probes: happy/refusal/escalation }
    SkillPackage *-- Manifest
    SkillPackage *-- Charter
    SkillPackage *-- DeepKnowledge
    SkillPackage *-- Contracts
    SkillPackage *-- SelfTest
    Manifest ..> Registry : registered (REG)
    Charter ..> Loader : layered load (LDR)
    SelfTest ..> Validator : preflight & CI (VAL)
```

## 2. The 21 Mandatory Parts

Placement key: **[M]** manifest · **[L1]/[L2]/[L3]** charter layers · **[C]** contracts/ · **[T]** self-test.

1. **Identity [M]** — **SKA-01 (MUST)** `id` (`skl.<category>.<name>`, permanent),
   name, category (one, from CAT), template pin, version, framework/AEGIS compat ranges.
2. **Purpose [L1]** — **SKA-02 (MUST)** one sentence (SKF-02) + the gap evidence that
   justified creation (LCY-01 reference). If the sentence needs "and", split the skill.
3. **Authority [M+L1]** — **SKA-03 (MUST)** owned domains (exclusive, REG-02), decision
   rights within them, veto powers if any (guardian-class only), and the authority's
   *source* (which runtime/pack rule grants it — SKF-10).
4. **Responsibilities [L1]** — **SKA-04 (MUST)** the duties others may rely on,
   as verb phrases, each mapping to at least one capability.
5. **Non-Responsibilities [L1]** — **SKA-05 (MUST)** explicit adjacent duties this skill
   does NOT hold, each naming who does (`→ skl.x`). Minimum 3 entries (SKF-06) —
   a skill that can't name its neighbors doesn't know its borders.
6. **Dependencies [M]** — **SKA-06 (MUST)** three kinds, separately listed: skill deps
   (co-loaded L1s, LDR-05), knowledge deps (doc ids it needs in bundles), tool deps
   (checkers/scripts it invokes). Cycles forbidden (REG-05).
7. **Capabilities [M]** — **SKA-07 (MUST)** concrete verb phrases used for assignment
   matching (REG-04). Adjectives ("expert", "advanced") are banned vocabulary.
8. **Limitations [M+L1]** — **SKA-08 (MUST)** honest constraints: what it must not
   attempt, minimum model tier, data-clearance ceiling, known blind spots. Limitations
   are routing inputs, not humility theater.
9. **Input Contract [C]** — **SKA-09 (MUST)** required briefing fields + schemas.
   Garbage-in refusal is a duty (REG-03): work on a deficient briefing is invalid work.
10. **Output Contract [C]** — **SKA-10 (MUST)** producible artifact types + schemas +
    mandatory provenance stamps (INV-4). Outputs outside the contract fail QAE.
11. **Quality Contract [C]** — **SKA-11 (MUST)** measurable bars every output clears
    *before leaving the skill* (self-QA): checklists, thresholds, evidence obligations.
    Unmeasurable bars ("high quality") fail validation.
12. **Review Contract [C]** — **SKA-12 (MUST)** two directions: what reviews this
    skill's outputs require beyond the risk spine; and — if review-capable — its lens
    charter: what it reviews for others, at which depths (REV-04), with which checklist.
13. **Performance Contract [C]** — **SKA-13 (MUST)** token footprints per layer
    (LDR-09), expected cost class per task class, default timeboxes, and the
    escalate-when-exceeded duty (never silently burn budget — INV-7).
14. **Documentation Contract [C]** — **SKA-14 (MUST)** what it must document per output
    (docs-with-code duties), which registries it maintains, and what it must write to
    memory at task close (MEM-01 classes it feeds).
15. **Activation Rules [M]** — **SKA-15 (MUST)** trigger predicates over the Task
    Profile (domains + confidence floors, risk flags, path globs, intents) — evaluated
    by LDR-03. Triggers are tight by design: over-inviting is measured and narrowed (LDR-11).
16. **Deactivation Rules [M]** — **SKA-16 (MUST)** conditions under which the skill
    exits an active task (domain evaporated on re-scope, phase completed) — with the
    handoff duty (SKA-18) applying on exit.
17. **Escalation Rules [L1]** — **SKA-17 (MUST)** named triggers → destinations mapped
    to DIR-13 rungs: what goes to the lead, what to the Director, what convenes a
    council, what is *always* human (pack surfaces). "When unsure, escalate with an
    options analysis" is the universal default.
18. **Failure Handling [L2]** — **SKA-18 (MUST)** what the skill does when it cannot
    fulfill: declare `blocked` with named blocker (LCY-03), degrade honestly (partial
    output clearly marked partial), checkpoint + handoff note (LCY-06). Faking
    completeness is the cardinal skill sin — grounds for immediate demotion (LCY-09).
19. **Self Review [L2]** — **SKA-19 (MUST)** the pre-handoff protocol: cold re-read of
    own output, contract self-check (SKA-09..14), confession of weakest points (adopted
    from the reference pack's REV-003 — an empty confession fails the gate).
20. **Examples [L3]** — **SKA-20 (MUST)** ≥2 worked examples: realistic briefing →
    exemplary output, annotated with *why* it's exemplary. Examples are few-shot
    grounding for whatever model hosts the skill (PRT).
21. **Anti-Patterns [L3]** — **SKA-21 (MUST)** ≥3 named failure modes with detection
    cues ("if you notice yourself doing X — stop, do Y"). Anti-patterns come from real
    escapes where they exist (LCY-10 feeds this section forever).

## 3. Coherence Rules (cross-part integrity)

- **SKA-22 (MUST)** Every capability (7) traces to ≥1 responsibility (4) and ≥1 output
  type (10); every responsibility traces to ≥1 capability. Orphans fail validation.
- **SKA-23 (MUST)** Every escalation trigger (17) and failure mode (18) is exercised by
  ≥1 probe in self-test (VAL-06) — untested escape hatches are decorative.
- **SKA-24 (MUST)** Charter layers respect declared footprints (LDR-09); L1 ≤ 150
  tokens-reference, L2 ≤ 1,000 (PRT-04 defines the reference measurement).
- **SKA-25 (MUST)** The manifest is the index: everything machine-actionable lives in
  YAML; prose never contradicts manifest (manifest wins; contradiction fails CI).
