---
id: DOC-CR-17
title: Analytics & Telemetry Rules
version: 1.0.0
status: Active
authority: L1
prefixes: [DATA]
last-updated: 2026-07-05
---

# Chapter 17 — Analytics & Telemetry

## Why this chapter exists

We need evidence that children actually learn (EDU-6) and that the product actually
performs (PER rules) — while collecting radically less data than the industry considers
normal (PRIV rules outrank every analytics desire). This chapter defines the narrow,
audited pipe through which measurement is allowed to exist.

## 1. Governance

- **DATA-001 (MUST)** Analytics serve exactly three purposes: (a) learning-efficacy
  validation, (b) product quality (crashes, performance, funnels), (c) the parent's local
  progress view. Marketing/behavioral profiling purposes are constitutionally excluded.
- **DATA-002 (MUST)** **The Event Registry (SPEC-EVENTS) is law:** every event declares
  name (NAME-013), schema, purpose (a/b/c above), retention class, and owner — *before*
  emission code is written. Unregistered events fail CI (typed emission generated from the
  registry).
- **DATA-003 (MUST)** Every new/changed event passes the Privacy Checklist (PRIV-007).
  Default answer to "can we also log…?" is no.
- **DATA-004 (MUST)** First-party pipeline only: events go to our own endpoint
  (PRIV-003). Introducing any analytics vendor requires ADR + legal review + owner
  sign-off, and would still be first-party-proxied.

## 2. Data Shape

- **DATA-005 (MUST)** Event payloads contain: anonymous install ID (PRIV-004), app
  version, device class (tier bucket, not fingerprint), coarse timestamp, and
  registry-approved fields only. Forbidden everywhere: names, free text, audio, precise
  geo, hardware IDs, ad IDs.
- **DATA-006 (MUST)** Learning analytics use content IDs and skill states
  (`letter.m: recognizes→names`), never raw interaction streams. Aggregate before ship
  where aggregation suffices.
- **DATA-007 (MUST)** The parent progress dashboard computes from **local** save data —
  it requires zero telemetry and works fully offline. Telemetry is for us, aggregated;
  the dashboard is for the parent, local (PRO-6).
- **DATA-008 (MUST)** Retention: raw events ≤ 90 days, then aggregate-or-delete;
  crash payloads ≤ 180 days. Retention jobs are automated, not aspirational.

## 3. Operations

- **DATA-009 (MUST)** Consent & control: telemetry defaults per strictest applicable
  regulation, with a parent-gated toggle; "off" means zero non-essential network events
  (crash reporting may remain if legally cleared as essential, else it's off too).
- **DATA-010 (MUST)** Offline queue: bounded (≤ 500 events / ≤ 1 MB), oldest-dropped,
  flushed on connectivity with backoff (OFF-006); telemetry failures are invisible to
  gameplay (ERR-008).
- **DATA-011 (MUST)** Sampling: performance RUM (frame-rate distributions, load timings)
  ships from a ≤ 10% session sample — enough signal, minimal pipe.
- **DATA-012 (MUST)** Telemetry is *used*: a standing weekly review (DOC-FLOW §Maintenance)
  reads crash-free rate, perf distributions, and funnel health; unreviewed telemetry for a
  month triggers shrinking the registry (collect less) — data we don't read, we don't collect.
- **DATA-013 (MUST)** Remote config / kill-switch: feature flags may be remotely disabled
  (SEC-006) for incident response; remote config never delivers code or content that
  bypasses review gates.
- **DATA-014 (MUST)** Experiments (A/B): allowed only on non-manipulative variables
  (pacing, scaffolding depth, celebration variants — never reward schedules tuned for
  engagement-maximization), require a written hypothesis + fixed stop date, and follow
  EDU-6 evidence standards.
