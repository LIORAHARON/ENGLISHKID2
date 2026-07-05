---
id: AEG-SKF-00
title: Skill Framework — The Skill Constitution
prefix: SKF
version: 1.0.0
status: Active
part-of: AEG-RS (normative volume)
last-updated: 2026-07-05
---

# The Skill Constitution

## §0 — What this volume is

**No skill may exist before this framework; every skill inherits from it.** This volume
is not the Skill Library — it is the operating system every skill runs on: the anatomy a
skill must have, the categories and priorities it lives in, the protocols it speaks, the
lifecycle it traverses, the quality bar it must clear, the templates it is born from, the
generator that births it, the validation that guards it, and the runtime integration that
animates it.

**Position in the law:** this volume is a normative part of the AEGIS Runtime Spec
(AEG-RS) and inherits it entirely. Where the runtime already legislates (REG, LDR, LCY,
COM, MDL), this framework **elaborates for skill authors and tightens** — it never
contradicts (INV-6). Every mounted Project Pack's constitution outranks any skill within
that pack's scope.

```mermaid
flowchart TD
    RS["AEGIS Runtime Spec<br/>(INV, risk spine, subsystems)"]
    SKF["Skill Framework (this volume)<br/>the constitution of skills"]
    TPL["Archetype Templates<br/>(templates/)"]
    GEN["Skill Generator<br/>(framework §06)"]
    SKL["Skills<br/>(registry/skills/*)"]
    PACK["Project Packs<br/>(values & domain law)"]

    RS -->|"inherited entirely"| SKF
    SKF -->|"structure & defaults"| TPL
    TPL -->|"instantiation only path"| GEN
    GEN -->|"Draft records"| SKL
    TPL -.->|"manual authoring (bootstrap)"| SKL
    PACK -.->|"outranks in-scope"| SKL
    SKL -->|"conform to & cite"| SKF
```

## §1 — The Ten Skill Laws (SKF)

- **SKF-01 (MUST)** **Framework precedence:** a skill record that deviates from this
  volume is invalid at the point of deviation, regardless of quality elsewhere.
  Registration validation (VAL §1) enforces mechanically.
- **SKF-02 (MUST)** **One skill, one mandate:** a skill has exactly one reason to exist,
  stated in one sentence. A skill needing "and" in its purpose is two skills.
- **SKF-03 (MUST)** **Skills are knowledge, not software and not prompts:** pure
  markdown + YAML, model-agnostic (PRT rules), executable by any capable worker. A skill
  never contains vendor-specific syntax, API calls, or model names.
- **SKF-04 (MUST)** **Layered by construction:** every skill ships L1/L2/L3 layers with
  honest token footprints (LDR-08/09). Monolithic charters fail validation.
- **SKF-05 (MUST)** **Contracts or it doesn't ship:** all six contracts (input, output,
  quality, review, performance, documentation) present and schema-valid (SKA §3).
- **SKF-06 (MUST)** **Negative space is mandatory:** Non-Responsibilities and
  Limitations are required sections with real content — the boundaries of a skill are
  as load-bearing as its powers; empty negative space is how overlap wars start.
- **SKF-07 (MUST)** **Self-validating:** every skill carries a preflight and self-test
  probes (VAL §2–3) and refuses execution loudly when its preconditions fail. A skill
  that limps is worse than a skill that halts.
- **SKF-08 (MUST)** **Evidence-born, evidence-judged:** skills are created from
  demonstrated gaps (LCY-01) and continuously judged by scorecards (TEL-02) — never by
  self-description.
- **SKF-09 (MUST)** **Templates are the only birth canal:** every skill — generated or
  hand-authored — instantiates an archetype template (templates/) and pins its version.
  Freeform skills fail validation (consistency is structural, not aspirational).
- **SKF-10 (MUST)** **Citable everything:** skills cite runtime rules, pack rules, and
  framework sections by ID in their charters; uncited authority claims are invalid
  (mirrors AIC-3 of the reference pack, platform-wide).

## §2 — What a skill IS and IS NOT

| A skill IS | A skill IS NOT |
|---|---|
| a versioned unit of expertise: charter + contracts + knowledge + probes | a worker (worker = skill × model × context, instantiated by the runtime) |
| the authority definition for a domain | a tool (tools are executables under `tools/`; skills may *require* tools) |
| model-portable knowledge | a prompt or persona blob |
| a registry citizen with telemetry | a folder of tips |

## §3 — Volume Map

| File | Prefix | Covers (mission §) |
|---|---|---|
| `00-SKILL-CONSTITUTION.md` | SKF | laws, position, diagrams, self-review (§14) |
| `01-skill-anatomy.md` | SKA | the 21-part Skill Specification (§1) |
| `02-categories-and-priority.md` | CAT, PRI | categories (§2), priority system (§3) |
| `03-communication-and-ownership.md` | SCM | skill-side communication (§4) |
| `04-lifecycle-quality-versioning.md` | LQV | lifecycle (§5), quality standard (§6) |
| `05-registry-search-compatibility.md` | SRG | registry, search, tags, compat (§9) |
| `06-generator-and-validation.md` | GEN, VAL | generator (§8), validation (§10) |
| `07-runtime-integration-portability.md` | RTI, PRT | runtime loading (§11), model portability (§12) |
| `templates/` | — | base skeleton + 9 archetype templates: the mission's 8 + `specialist` (advisory domain experts — added by self-review iteration 1) (§7) |

## §4 — Framework Dependency Graph

```mermaid
flowchart LR
    BASE["templates/_base.md<br/>(canonical skeleton)"]
    ARCH["architect"] & ENG["engineer"] & REVR["reviewer"] & DIRT["director"]
    QAT["qa"] & RES["research"] & GRD["guardian"] & AUD["auditor"] & SPC["specialist"]

    BASE --> ARCH & ENG & REVR & DIRT & QAT & RES & GRD & AUD & SPC
    ARCH & ENG & REVR & DIRT & QAT & RES & GRD & AUD & SPC -->|"pinned template@version"| INST["instantiated skills<br/>(registry/skills/*)"]
    INST -->|"manifest"| REG["REG registry"]
    INST -->|"layers"| LDR["LDR loader"]
    INST -->|"states"| LCY["LCY lifecycle"]
    INST -->|"probes"| VAL["VAL validation"]
    INST -->|"scorecards"| TEL["TEL telemetry"]
```

## §5 — Amendment & Compatibility

- **SKF-11 (MUST)** This volume amends per RS-01 (meta-council + owner for law-level
  changes). Every skill pins `framework-compat` (SRG schema) **against the volume
  version — the version of this file (AEG-SKF-00), which bumps whenever any framework
  file bumps at equal or higher semver significance**. Individual file versions are
  internal bookkeeping; the compat anchor is one number. A framework major bump suspends
  non-conforming skills until revalidated (mirrors RS-02).
- **SKF-12 (MUST)** Template changes propagate: template minor → instantiated skills
  flagged `template-stale` at next registry CI, refresh within one release train;
  template major → skills re-validated before next assignment (GEN §3).

## §6 — Self-Review Log (mission §14)

Adversarial self-review ran after authoring; iterations continue until no critical
weakness remains.

| Iter | Date | Findings | Resolution |
|---|---|---|---|
| 1 | 2026-07-05 | **Five weaknesses found:** (1) template defaults ambiguous — is lowering a tier "tightening"? no locked-vs-default distinction; (2) archetype coverage gap — no behavioral archetype for advisory domain experts (art, pedagogy, business…); (3) `framework-compat` anchor undefined (file vs volume version); (4) cross-spec gap: PRI-05 requires disjoint decision scopes but PLN-02's node schema didn't carry them; (5) `skill-index` absent from FLD's generated-index list | All fixed in v1.0.0 before ratification: GEN-08 (locked 🔒 vs default fields, validator-enforced); `templates/specialist.md` added (9 archetypes; §3 map + §4 graph updated); SKF-11 clarified (volume version = the one compat anchor); PLN-02 amended + spec/09 → v1.1.0; spec/18 index line amended |
| 2 | 2026-07-05 | Re-scan: new IDs collision-free (GEN-08, SKA/PRI/SRG refs valid); one typo defect found and fixed during authoring (stray non-English token in SCM-07 — caught by the framework's own review discipline). **Residual accepted risks:** (a) behavioral-archetype selection for exotic categories requires judgment — mitigated by the specialist archetype + the SKF-12 new-archetype path; (b) ±15% reference-tokenizer tolerance (PRT-04) is heuristic — recalibrated at RS-04 retrospectives; (c) probe adequacy ultimately rests on auditor sampling (theater risk) — explicitly in the auditor archetype's mandate (VAL-06 enforcement) | **No critical weakness remains.** Minors carry named mitigations; next review at first RS-04 retrospective or first real skill registration, whichever comes first |
