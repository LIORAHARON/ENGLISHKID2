# ADR-003 — Client Persistence: IndexedDB behind a StorageService port

| Field | Value |
|---|---|
| Status | **Proposed** (owner ratification required — blocks first code) |
| Date | 2026-07-05 |
| Deciders | Project Owner + Technical Director |
| Rules touched | ARCH-003/019; STATE-002/003; ERR-006; OFF-002/004 |

## Context

Persistence carries the project's most sacred data: children's learning progress
(Invariant: never lost — ERR-006, STATE-002). Requirements: async (no main-thread blocking,
PERF-005); structured data with realistic quota (multiple profiles × mastery history +
cached-content bookkeeping); atomic-write + backup patterns implementable; works on Tier C
Safari; survives offline-first usage (OFF-004); swappable when future cloud sync arrives
(SCA-3).

## Options considered

### Option 1 — IndexedDB via the `idb` micro-wrapper
- **Pros:** async by design; structured stores fit save-schema versioning (STATE-002);
  quota in the hundreds of MB with `navigator.storage.persist()` (OFF-002); universal
  support incl. Tier C Safari; `idb` adds ~1 KB for sane promises.
- **Cons/Costs:** API verbosity (hidden behind our port anyway); Safari eviction quirks —
  mitigated by persist() + backup-slot strategy (ERR-006) + OFF-007 eviction-recovery tests.

### Option 2 — localStorage
- **Cons (disqualifying):** synchronous (violates PERF-005 in any hot path); ~5 MB cap
  breaks multi-profile history; string-only forces JSON churn (PERF-005 again); no
  transactionality for atomic writes (ERR-006 unimplementable cleanly).

### Option 3 — OPFS (Origin Private File System)
- **Pros:** file semantics, fast.
- **Cons:** support/maturity on Tier C Safari versions is the exact opposite of our floor
  strategy (PLAT-002); tooling immature; no advantage for our data shapes today.

## Decision

**IndexedDB, accessed exclusively through the `StorageService` port (ARCH-003), using the
`idb` wrapper as the adapter's internal dependency.** localStorage is permitted for boot
flags only (≤ 1 KB total, e.g., "returning visitor" hint before IDB opens).

## Consequences

- The port surface is designed for the future cloud-sync adapter (SCA-3): all writes are
  versioned save-documents (STATE-002), no adapter-specific leakage into `core/`.
- Backup-slot + atomic-swap logic lives in the adapter, tested by the failure-path and
  migration suites (TEST-009/011).
- `idb` goes through the dependency ADR checklist as part of this ADR (size ~1 KB gz,
  MIT, no runtime phone-home — passes CODE-030/033).
- **Revisit triggers:** cloud sync ADR (parent accounts); or OPFS reaching full Tier C
  support *and* a measured need it solves.
