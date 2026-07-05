---
id: DOC-CR-13
title: Audio & Speech Recognition Rules
version: 1.0.0
status: Active
authority: L1
prefixes: [AUDIO, SPEECH]
last-updated: 2026-07-05
---

# Chapter 13 — Audio & Speech Recognition

## Why this chapter exists

Audio is the primary instruction channel for a pre-reader (UXP-1) — it is to this product
what text rendering is to a news site: the core content pipeline. Speech recognition is
the single most privacy-sensitive capability we may ever ship (a child's voice), so its
rules are written *before* the feature exists, deliberately strict.

## 1. Audio Architecture (AUDIO)

- **AUDIO-001 (MUST)** One **Audio Director** service owns all playback across shell and
  game: three channels — `vo` (voice), `sfx`, `bgm` — with per-channel volume,
  parent-configurable, persisted per profile.
- **AUDIO-002 (MUST)** Mixing law: VO ducks BGM by ~12 dB automatically; SFX never plays
  over VO instruction onset (queued or dropped by priority); exactly **one VO stream at a
  time**, managed by a priority queue (instruction > feedback > ambient banter).
  *Why:* overlapping speech is the #1 audio failure in kids' apps.
- **AUDIO-003 (MUST)** Autoplay policy compliance: audio unlocks on the first user
  gesture via the standard silent-buffer resume; the pre-unlock state is designed (a
  visual "tap to start" moment), not accidental.
- **AUDIO-004 (MUST)** Every interactive element has an audio response (UXP-3); every
  instruction has a replay affordance (a consistent "say it again" button — A11Y-009).
- **AUDIO-005 (MUST)** VO lines are content, not code: registered keys (NAME-012), locale
  variants, script text stored alongside for review/captioning (TEST-008 enforces
  completeness).
- **AUDIO-006 (MUST)** Sequencing uses the Audio Director's completion events/markers —
  gameplay never `setTimeout`s around an assumed clip length (ANIM-012).
- **AUDIO-007 (MUST)** Lifecycle: visibility-hidden mutes all channels instantly
  (PLAT-007); pause stops VO (resume restarts the line, never resumes mid-word); scene
  shutdown releases scene-scoped audio (MEM-008).
- **AUDIO-008 (MUST)** BGM is calm-by-default, loopable without seam, per-scene assigned,
  and disabled entirely in reduced-stimulation mode (ACC-4).
- **AUDIO-009 (SHOULD)** Micro-SFX variation: high-frequency sounds (taps, pops) rotate
  among ≥ 3 pitch/sample variants to avoid irritation fatigue (for the child *and* the
  parent in the room).

## 2. Speech Recognition (SPEECH) — dormant capability, pre-regulated

- **SPEECH-001 (MUST)** Speech features are OFF by default, invisible until a parent
  explicitly enables them behind the parent gate, with a plain-language explanation of
  exactly what is processed and where.
- **SPEECH-002 (MUST)** **On-device processing only.** Child audio never leaves the
  device: no cloud STT, no vendor streaming (the Web Speech API's server-backed modes are
  therefore **prohibited** for child audio). Any exception would require: verifiable
  parental consent flow, a signed DPA, legal review, and an L0-level amendment — treat as
  effectively never.
- **SPEECH-003 (MUST)** Zero retention: raw audio is processed in memory and discarded;
  no recordings persisted, transmitted, or attached to telemetry. Derived data is limited
  to non-biometric scores (e.g., "attempt detected / confidence band") and follows DATA rules.
- **SPEECH-004 (MUST)** Microphone state is always visible: a clear, child-legible
  listening indicator whenever the mic is open; mic opens only during explicit
  speak-prompts, never continuously.
- **SPEECH-005 (MUST)** Full playability without speech: every speech activity has a
  non-speech interaction path of equal learning value; mic-permission denial degrades
  silently to that path (ACC — and children in loud/quiet environments).
- **SPEECH-006 (MUST)** Kind evaluation: recognition never scores a child negatively.
  Low confidence yields modeling-and-retry ("Let's say it together — A!"), bounded to two
  gentle retries before celebrating the attempt and moving on (EDU-4, GAM-3).
- **SPEECH-007 (MUST)** Accuracy realism: preschool speech has high recognizer variance;
  thresholds are tuned generously toward false-accept and validated in child playtests
  before GA (TEST-020).
- **SPEECH-008 (MUST)** The speech engine is a `services/` adapter (ARCH-003) — swappable,
  bulkheaded (ERR-008), and its failure mode is always SPEECH-005's degrade path.
