# ADR-005 — Analytics Approach: none in Phase 1; first-party collector when needed

| Field | Value |
|---|---|
| Status | **Proposed** (owner ratification required) |
| Date | 2026-07-05 |
| Deciders | Project Owner + Technical Director (guardian domain) |
| Rules touched | DATA-001…014; PRIV-003/004; LOG-007 |

## Context

CR-17 defines *how* measurement must behave; this ADR decides *what infrastructure*
implements it, and *when*. Constitutional constraints already exclude the industry
default (third-party SDKs — PRIV-003). The real question is timing and build-vs-adopt
for a first-party pipe. Phase 1's actual measurement needs are: crash visibility and
basic quality signals — while the parent dashboard is local-only by rule (DATA-007) and
needs no telemetry at all.

## Options considered

### Option 1 — Phase 1: zero remote telemetry; Phase 2: minimal first-party collector
- **Phase 1:** no network measurement at all. Diagnostics = local ring buffer (LOG-005)
  surfaced through the parent-area "report a problem" flow (manual, consent-implicit,
  parent-initiated). Learning progress = local save data (DATA-007 already guarantees this
  works).
- **Phase 2 trigger:** first real release audience. Build the minimal collector: a
  same-origin/first-party endpoint (e.g., a worker on the hosting vendor per ADR-004)
  accepting only SPEC-EVENTS-registered, schema-validated events (DATA-002/005), with
  retention jobs (DATA-008).
- **Pros:** ships Phase 1 with a *perfect* privacy posture (we possess nothing); forces
  SPEC-EVENTS to exist before any event does; collector scope is a week of work, not a
  platform.
- **Cons:** no field crash data during early development — mitigated by staging QA matrix
  + the manual report flow.

### Option 2 — Self-hosted analytics product (e.g., Plausible/Umami) from day one
- **Pros:** dashboards for free.
- **Cons:** page-analytics shape (visits/referrers) is mostly irrelevant to our event
  model (DATA-006); another origin + service to secure and audit for a children's product;
  more data than DATA-001 purposes justify — violates data minimization in spirit.

### Option 3 — Commercial/third-party SDK (GA4, Firebase, Amplitude…)
- **Disqualified by constitution:** PRIV-003 forbids third-party trackers in the child
  surface. Listed only to record that it was consciously excluded, permanently.

## Decision

**Option 1.** Phase 1 ships with zero remote telemetry; the first-party minimal collector
is built when a real audience exists, on SPEC-EVENTS rails, first event = crash report
(LOG-007).

## Consequences

- The privacy policy for Phase 1 is one honest sentence ("nothing leaves your device") —
  a trust asset (MIS-3).
- Crash-blindness in the field until Phase 2 — accepted deliberately; REL-005 triggers
  rely on staging + manual reports until then.
- The TelemetryService port (ARCH-003) exists from the first build with a no-op adapter,
  so enabling the collector later is an adapter + consent-flow change, not a refactor.
- **Revisit triggers:** Phase 2 audience launch (build collector); any legal-landscape
  change; any proposal to add a vendor (returns here, expects rejection).
