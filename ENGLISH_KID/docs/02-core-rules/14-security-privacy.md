---
id: DOC-CR-14
title: Security & Privacy Rules
version: 1.0.0
status: Active
authority: L1
prefixes: [SEC, PRIV]
last-updated: 2026-07-05
---

# Chapter 14 — Security & Privacy

## Why this chapter exists

We are building for the most protected class of users on the internet. COPPA, GDPR-K, and
— more binding than either — Constitutional Invariants 1–3 and 6 make privacy an
architecture property, not a policy page. The cheapest way to protect children's data is
to *never possess it*; these rules encode data-minimalism as the default physics of the
project.

## 1. Privacy (PRIV)

- **PRIV-001 (MUST)** **Data minimization as architecture:** the child surface collects
  no PII — no names, no emails, no photos, no free-text input, no contacts, no location,
  no device fingerprinting. Child profiles are avatar + preset nickname choices only
  (no free-text naming). *Why preset nicknames:* free text is a PII side-channel
  ("Danny Cohen" as profile name).
- **PRIV-002 (MUST)** No child accounts. Identity is device-local profiles. Any future
  cloud sync is parent-account-based, opt-in, encrypted, and requires its own privacy
  review + ADR before design begins.
- **PRIV-003 (MUST NOT)** No third-party SDKs in the child surface: no ad networks
  (Invariant 1), no social SDKs, no third-party analytics, no external fonts/CDNs that see
  user IPs beyond our own hosting. Every external network endpoint the app may contact is
  enumerated in a committed allowlist; CI fails on unlisted endpoints.
- **PRIV-004 (MUST)** The only identifier is a random, locally generated install ID —
  rotated on data reset, never derived from hardware, never linked to any external identity.
- **PRIV-005 (MUST)** Parent gate (Invariant 6) protects: settings, external links,
  purchases, microphone enablement, data controls. Gate mechanics must defeat a
  preschooler but not exclude adults with disabilities: current standard — hold-to-confirm
  plus a spoken-number entry task; mechanics are revisited annually.
- **PRIV-006 (MUST)** External links are minimal, parent-gated, and open with an explicit
  "leaving the app" interstitial in a new context. The child-facing world contains zero
  links (UXP-7).
- **PRIV-007 (MUST)** Any change that adds/modifies a data flow (new event, new field, new
  endpoint, new permission) requires the **Privacy Checklist** (DOC-QS §G5) and explicit
  owner approval. This is never batched into "misc changes."
- **PRIV-008 (MUST)** Data rights: full local data wipe (per profile and whole-device)
  available behind the parent gate, effective immediately, including queued telemetry.
  Future cloud features must ship deletion before they ship storage.
- **PRIV-009 (MUST)** A plain-language privacy policy is maintained in lockstep with
  actual behavior; a release whose behavior diverges from the published policy is a
  release-blocking defect. kidSAFE/COPPA self-audit checklist runs before any release that
  touches data surfaces.

## 2. Security (SEC)

- **SEC-001 (MUST)** Strict Content-Security-Policy: no inline script, no `eval`, no
  remote script origins beyond own hosting; framing disabled; HTTPS only with HSTS.
- **SEC-002 (MUST)** All external data (content packs, remote config, save imports) is
  schema-validated and size-capped before parsing side effects (CODE-004); content is data
  only (ARCH-004) — nothing executable ever loads from content.
- **SEC-003 (MUST)** No secrets in the client. Anything requiring a secret lives behind a
  first-party endpoint. API keys shipped client-side are treated as public and scoped
  accordingly.
- **SEC-004 (MUST)** Supply chain: lockfile-pinned versions (CODE-032); provenance-checked
  installs; no postinstall-script dependencies without review; dependency diff reviewed on
  every update PR; `high`+ vulnerabilities block CI.
- **SEC-005 (MUST)** Runtime hardening of adult surfaces: parent-area inputs sanitized and
  length-capped; any future auth follows OWASP ASVS L2 as the review baseline.
- **SEC-006 (MUST)** Remote config/kill-switch payloads (DATA-013) are signed or fetched
  exclusively from own origin over TLS, schema-validated, and fail-closed to last-known-good.
- **SEC-007 (MUST)** Security review (checklist, threat-model delta) is part of the gate
  for: new endpoints, new permissions, new storage, parent-gate changes, and dependency
  majors.
- **SEC-008 (SHOULD)** Annual full self-audit against COPPA/GDPR-K + OWASP top 10 for the
  shipped surface, logged as an OS maintenance task.
