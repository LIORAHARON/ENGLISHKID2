---
id: DOC-CR-05
title: Error Handling & Logging Rules
version: 1.0.0
status: Active
authority: L1
prefixes: [ERR, LOG]
last-updated: 2026-07-05
---

# Chapter 05 — Error Handling & Logging

## Why this chapter exists

Our user cannot read an error message, cannot press "retry," and will blame themselves
when the screen freezes (Invariant 5: the child never sees an error). Error handling here
is therefore a *UX discipline*: errors must be absorbed, recovered, or gracefully degraded
— while leaving adults (and telemetry) a full diagnostic trail.

## 1. Error Doctrine

- **ERR-001 (MUST)** The child never sees: error text, stack traces, broken layouts,
  frozen screens, dead buttons, or blank canvases. Every failure path terminates in one of
  the recovery tiers of ERR-002.
- **ERR-002 (MUST)** Recovery ladder — every failure is classified and handled at the
  lowest sufficient tier:
  - **T0 Retry silently** (transient: asset fetch, storage write) — bounded retries with
    backoff, invisible if within its time budget.
  - **T1 Degrade** (non-essential capability lost: a particle texture, BGM) — feature
    disables itself; play continues; degradation logged.
  - **T2 Safe reset** (scene unrecoverable) — transition through a friendly loading moment
    back to the last safe scene, progress intact, guide character welcomes the child back.
  - **T3 Parent surface** (persistent/fatal: storage corrupt, incompatible browser) —
    calm, adult-worded screen behind the child-safe visual, with diagnostics for support.
- **ERR-003 (MUST)** Error taxonomy is typed: every thrown/returned error is a
  `DomainError` subtype carrying `severity` (T0–T3), `scope`, `cause`, and a stable `code`.
  Raw `throw new Error("oops")` fails review outside prototypes.
- **ERR-004 (MUST)** Handle-or-propagate: catching an error and continuing without
  (a) recovery action and (b) log entry is forbidden (no swallowed catches).
- **ERR-005 (MUST)** Global last-resort handlers (`window.onerror`,
  `unhandledrejection`, engine error hooks) are installed at boot, route to the crash
  reporter (LOG-007), and trigger T2 recovery.
- **ERR-006 (MUST)** Save-data safety: writes are atomic (write-new-then-swap) with a
  rolling backup slot; a corrupt save triggers migration/repair, then backup restore —
  never data loss, never a crash loop. Corruption events are telemetry P0.
- **ERR-007 (MUST)** Every `await` in scene lifecycle code is guarded such that a
  rejection cannot strand the scene half-built (preload guards + timeout budgets).
- **ERR-008 (MUST)** Third-party/adapter failures are contained at the adapter: a failing
  telemetry or speech adapter can never take gameplay down (bulkhead principle).
- **ERR-009 (SHOULD)** Failure paths are tested as first-class scenarios (TEST-009):
  the "asset fails to load" test is as mandatory as the happy path.

## 2. Logging Doctrine

- **LOG-001 (MUST)** All logging flows through the `LogService` (leveled: `debug`, `info`,
  `warn`, `error`). Direct `console.*` calls fail lint (allowed only inside the LogService
  dev sink).
- **LOG-002 (MUST)** Levels mean things: `error` = a rule of this chapter fired (T1+);
  `warn` = budget/anomaly approaching; `info` = lifecycle milestones (session, scene,
  save); `debug` = development detail, compiled out of production.
- **LOG-003 (MUST)** Logs are structured (`event`, `scope`, machine-readable fields), not
  prose sentences. *Why:* logs feed the ring buffer and crash reports; prose is unparseable.
- **LOG-004 (MUST)** **No PII, ever** — no child names/nicknames, no free audio/text
  content, no precise timestamps tied to identity beyond the anonymous install ID
  (PRIV-004). Log fields are allowlisted at the type level.
- **LOG-005 (MUST)** Production keeps a bounded in-memory ring buffer (last ~200 entries,
  `info`+); it attaches to crash reports and to the parent-area "report a problem" flow.
- **LOG-006 (MUST)** Log namespaces mirror layers (`game/balloon-pop`, `core/mastery`,
  `services/storage`) and are filterable in the dev overlay.
- **LOG-007 (MUST)** Crash reporting endpoint (first-party, DATA rules apply) receives:
  error code, taxonomy fields, ring buffer, device class, app version — nothing more.
- **LOG-008 (MUST)** Logging costs are budgeted: no logging in per-frame paths in
  production (PERF-004); hot-path diagnostics use sampled counters, not log lines.
- **LOG-009 (SHOULD)** Dev overlay (toggleable, never shipped enabled) surfaces: FPS,
  heap, draw calls, active scene, log tail — the standard instrument panel for all
  performance work.
