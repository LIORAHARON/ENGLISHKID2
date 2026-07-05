---
id: DOC-CR-15
title: Accessibility Rules
version: 1.0.0
status: Active
authority: L1
prefixes: [A11Y]
last-updated: 2026-07-05
---

# Chapter 15 — Accessibility

## Why this chapter exists

WCAG was written for adults reading interfaces; our user is four and cannot read. This
chapter therefore does two jobs: applies WCAG 2.1 AA where it fits (shell, parent area),
and defines *stricter child-specific standards* where research on preschool motor,
visual, and cognitive development demands more (ACC-5). Accessibility here is designed-in
(Invariant 9): every rule applies at design time, not as an audit afterthought.

## 1. Motor & Touch

- **A11Y-001 (MUST)** Child-facing touch targets: minimum **88×88 CSS px** AND ≥ 9 mm
  physical on the reference device matrix; primary activity targets ≥ 120 px. (WCAG's
  44 px is the *adult* floor and applies only to parent-area controls.)
- **A11Y-002 (MUST)** Spacing ≥ 24 px between adjacent interactive targets; simultaneous
  visible choices for the child ≤ 4 by default (adaptivity may reduce to 2).
- **A11Y-003 (MUST)** Hitboxes are larger than visuals (generous padding), forgiving of
  wobble: touch-down + small drift still counts as a tap; accidental palm/multi-touch is
  rejected (first-touch wins).
- **A11Y-004 (MUST)** Interaction vocabulary: tap is the universal verb; drag is allowed
  from the 4+ design tier with magnetic snapping and no precision requirement;
  double-tap, long-press, pinch, and multi-finger gestures are **forbidden** in child
  surfaces.
- **A11Y-005 (MUST)** No time-limited responses in learning activities (ACC-3); idle
  triggers help, never timeout (UXP-4). Critical controls sit in the bottom/center reach
  zones, mirrored-layout-safe for left-handed reach.

## 2. Visual

- **A11Y-006 (MUST)** Contrast: instructional/interactive elements ≥ 4.5:1 against their
  background; large graphical targets ≥ 3:1; parent-area text WCAG AA. Verified with
  tooling per PR that touches visuals.
- **A11Y-007 (MUST)** Color never carries meaning alone (ACC-2): every color signal pairs
  with shape, icon, motion, or audio. Palettes are validated against common color-vision
  deficiencies (protan/deutan/tritan simulators) at design stage.
- **A11Y-008 (MUST)** Letterforms are the *content*: rendered at high contrast, large
  sizes, in curriculum-approved shapes (ASSET-019); decorative distortion of instructional
  letters is forbidden.

## 3. Auditory & Cognitive

- **A11Y-009 (MUST)** Every instruction is replayable via one consistent affordance
  (AUDIO-004); instructions are one-step, concrete, and ≤ 10 words spoken (EDU-7).
- **A11Y-010 (MUST)** Visual cues parallel all audio-critical information (deaf/HoH
  children and muted-tablet reality): demonstrations, highlights, and icons make every
  activity completable with sound off — audio-off completability is a QA checklist item.
- **A11Y-011 (MUST)** Caption metadata exists for all VO (AUDIO-005) and is displayed in
  parent-facing review surfaces; an optional "show words" mode may render VO text for
  co-play (print exposure), never as the sole channel.
- **A11Y-012 (MUST)** Consistent world grammar: navigation elements keep fixed positions,
  icons, and sounds across every screen (UXP-5). Layout consistency is an accessibility
  feature for cognitive load, not a style preference.

## 4. Motion, Sensory & Modes

- **A11Y-013 (MUST)** Reduced-motion and reduced-stimulation modes per ANIM-013 and
  AUDIO-008; both reachable via OS preference *and* parent settings.
- **A11Y-014 (MUST)** Photosensitivity: no flashing > 3 Hz, validated on celebration/FX
  sequences (ANIM-014).
- **A11Y-015 (MUST)** Shell/parent surfaces: full WCAG 2.1 AA — semantic HTML, keyboard
  navigability, focus visibility, screen-reader labels, honored OS font scaling.
- **A11Y-016 (SHOULD)** Future-proofing for switch access and external AT: child
  interactions remain single-point, sequential-focus-representable; no rule may introduce
  an interaction that fundamentally cannot map to switch scanning.
- **A11Y-017 (MUST)** Accessibility acceptance is part of Definition of Done (DOD) for
  every child-facing change: the A11Y checklist in DOC-QS §G4 runs per feature, and axe
  (or equivalent) runs in CI for shell surfaces.
