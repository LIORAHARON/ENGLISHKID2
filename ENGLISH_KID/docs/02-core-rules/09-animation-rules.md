---
id: DOC-CR-09
title: Animation Rules
version: 1.0.0
status: Active
authority: L1
prefixes: [ANIM]
last-updated: 2026-07-05
---

# Chapter 09 — Animation Rules

## Why this chapter exists

Animation is the language the product speaks to a pre-reader: it demonstrates tasks,
acknowledges touch, directs attention, and celebrates learning. Unmanaged, it is also the
top source of jank, distraction, and vestibular discomfort. These rules make motion a
designed system — purposeful, consistent, performant, and switchable.

## 1. Motion Language (consistency)

- **ANIM-001 (MUST)** The project maintains a single motion vocabulary (durations,
  easings, patterns) defined as named tokens — `motion.tap-ack`, `motion.card-enter`,
  `motion.celebrate-big` — used by both shell and game. Ad-hoc duration/easing literals
  fail review (CODE-009 applies to motion).
- **ANIM-002 (MUST)** Duration bands: micro-acknowledgment 80–150 ms; standard transition
  200–350 ms; attention cue 400–700 ms; celebration ≤ 2500 ms and always skippable
  (GAM-5). Nothing child-blocking may exceed these bands.
- **ANIM-003 (MUST)** Standard easings only (defined once): ease-out for entrances,
  ease-in for exits, spring/overshoot reserved for playful feedback. Linear only for
  continuous loops (clouds, water).
- **ANIM-004 (MUST)** Anticipation & follow-through on character/gameplay motion (squash,
  stretch, settle) per the motion guide — but never so long that it delays input readiness
  (see ANIM-010).

## 2. Attention & Pedagogy

- **ANIM-005 (MUST)** During an audio instruction, at most one attention-guiding motion
  runs; ambient/decorative loops pause or dim. *Why:* preschool attention follows motion —
  competing motion is pedagogy sabotage (EDU-7).
- **ANIM-006 (MUST)** The idle-help ladder (UXP-4) is animated: repeat (guide gestures) →
  demonstrate (target pulses) → rescue (correct answer glows/points). Timing parameters are
  content-tunable, not hardcoded.
- **ANIM-007 (MUST)** Celebrations scale with achievement (GAM-5): first-time mastery gets
  the full moment; routine correct answers get short variated acknowledgments from a
  rotation pool ≥ 3 variants. *Why:* repetition without variation trains kids to ignore it.

## 3. Performance & Hygiene

- **ANIM-008 (MUST)** Shell-side: only `transform` and `opacity` animate (PERF-015).
  Game-side: tween counts per scene are bounded and pooled; particle emitters have hard
  max-particle configs on the degradation ladder.
- **ANIM-009 (MUST)** Every tween/timeline is owned by its scene and killed on shutdown
  (MEM-003). Orphan tweens after scene exit are a leak-class defect.
- **ANIM-010 (MUST)** Input readiness: target elements become interactive within 300 ms of
  scene visual settle; entrance choreography never gates the child's ability to act beyond
  that. Celebrations never block the "continue" tap (GAM-5).
- **ANIM-011 (MUST)** Character spritesheet animations run ≤ 24 fps; loops must be
  seamless; idle animations budget ≤ 2 concurrent characters on Tier C.
- **ANIM-012 (MUST)** Audio-visual sync uses audio timeline markers/events, never
  parallel `setTimeout` choreography. *Why:* timers drift; markers don't.

## 4. Accessibility & Safety

- **ANIM-013 (MUST)** Reduced-motion mode (ACC-4): honored from `prefers-reduced-motion`
  and the parent setting; replaces movement with fades/highlights; ambient parallax and
  camera motion disable. Every animated component ships its reduced variant — a missing
  reduced variant is a blocking defect.
- **ANIM-014 (MUST NOT)** No flashing above 3 Hz, no full-screen luminance strobing, no
  rapid parallax/zoom shake beyond gentle amplitudes (photosensitivity & vestibular safety).
- **ANIM-015 (MUST)** Motion never carries meaning alone: any state communicated by motion
  is also communicated by audio and/or a static visual change (ACC-2).
