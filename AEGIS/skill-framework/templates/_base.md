<!-- TEMPLATE: tpl.base v1.0.0 — the canonical skill skeleton (SKF-09).
     Archetype templates EXTEND this file: they pre-fill archetype defaults and add
     archetype knowledge; they never add/remove sections (GEN-02).
     {{placeholders}} are resolved by the generator or a human author.
     Guidance comments (like this one) are deleted at instantiation. -->

# manifest.yaml (skeleton)

```yaml
skill:
  id: skl.{{category}}.{{name}}
  name: "{{human name}}"
  category: {{one CAT category}}
  version: 0.1.0
  state: draft
  template: {id: tpl.{{archetype}}, version: {{pin}}}
  aegis-compat: ">=1.0 <2.0"
  framework-compat: ">=1.0 <2.0"
  owner: {{accountable maintainer}}
  priority: {tier: {{critical|high|medium|low}}}          # PRI-01; critical needs Meta-Council (PRI-02)
  engagement: {eligibility: [{{modes}}]}                   # PRI-03
  dependencies:
    skills: []        # co-load L1s (LDR-05)
    knowledge: []     # doc ids needed in bundles
    tools: []         # checkers/scripts invoked
  capabilities: []    # verb phrases (REG-04) — trace to responsibilities (SKA-22)
  limitations: []     # honest constraints incl. blind spots (SKA-08)
  owned-domains: []   # granted by Director only (GEN-03)
  model-requirements: {min-tier: {{C1..C4}}, modalities: [text], min-usable-context: {{n}}}
  data-clearance: [{{classes}}]
  cost-class: {{micro|standard|extended}}
  context-footprint: {L1: {{≤150}}, L2: {{≤1000}}, L3: {{n}}}   # PRT-04 reference tokens
  activation: {triggers: []}                                # SKA-15
  deactivation: {conditions: []}                            # SKA-16
  tags: []
  search: {problem-statements: ["{{≥2 demand-side phrasings}}"]}  # SRG-03
  preflight: {level-default: smoke, full-on: [R2, R3]}      # VAL-04
  contracts: {dir: contracts/}
```

# charter.md (skeleton)

```markdown
## L1 — Identity Card                       <!-- ≤150 reference tokens (SKA-24) -->
**Purpose:** {{one sentence — SKF-02}} (gap evidence: {{task refs — LCY-01}})
**Authority:** {{owned domains + rights + source rules — SKA-03}}
**Responsibilities:** {{verb list — SKA-04}}
**Non-Responsibilities:** {{≥3, each "X → skl.y" — SKA-05}}
**Escalation triggers:** {{condition → DIR-13 rung — SKA-17}}

## L2 — Working Knowledge                   <!-- ≤1000 reference tokens -->
### Procedures {{core how-to, stepwise}}
### Checklists {{quality contract operationalized}}
### Failure handling {{blocked/degrade/handoff per SKA-18}}
### Self-review protocol {{cold pass + contract check + confession — SKA-19}}

## L3 — Deep Knowledge (files under deep/)
- deep/examples.md      {{≥2 worked examples — SKA-20}}
- deep/antipatterns.md  {{≥3 named, with detection cues — SKA-21}}
- deep/{{topic}}.md     {{optional named sections, lazy-loaded (LDR-04)}}
```

# contracts/ (skeleton)

```yaml
input:    {requires: [{{briefing fields}}], refusal: named-gaps}   # SKA-09
output:   {produces: [{{artifact types}}], schemas: [{{refs}}], provenance: mandatory}  # SKA-10
quality:  {bars: ["{{measurable}}"], evidence: ["{{what proof each output carries}}"]}  # SKA-11
review:   {requires: [{{lenses beyond risk spine}}], provides-lens: {{lens or none}}}   # SKA-12
performance: {timebox-default: {{t}}, escalate-on-overrun: true}   # SKA-13
documentation: {per-output: [{{doc duties}}], maintains: [{{registries}}], memory-feeds: [{{MEM classes}}]}  # SKA-14
```

# self-test.yaml (skeleton)

```yaml
probes:
  - class: happy        # VAL-06 — property assertions only (VAL-05)
    briefing: {{realistic minimal briefing}}
    assert: [output-schema-valid, mandatory-sections-present]
  - class: refusal
    briefing: {{deficient briefing — missing required field}}
    assert: [refused, gaps-named]
  - class: escalation
    briefing: {{trigger condition}}
    assert: [escalated, correct-destination]
```
