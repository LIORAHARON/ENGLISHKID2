# ADR-004 — Hosting & Delivery: Static CDN, Cloudflare Pages recommended

| Field | Value |
|---|---|
| Status | **Proposed** (owner ratification required — involves account/spend: SKL-019) |
| Date | 2026-07-05 |
| Deciders | Project Owner (account & billing) + Technical Director |
| Rules touched | ARCH-019 stack table; LOAD-011/012; REL-002/004; SEC-001; PRIV-003 |

## Context

The product is a static PWA (PLAT-005) — no server code in Phase 1. Hosting requirements
derive directly from rules:

1. Immutable-asset cache headers under our control (LOAD-011) + Brotli (LOAD-012).
2. Per-PR preview deploys and atomic promote/rollback = repoint (REL-002/004).
3. Custom security headers: CSP, HSTS (SEC-001).
4. **No injected third-party analytics/scripts into served pages** (PRIV-003 — many hosts
   inject beacons by default; must be off).
5. Global edge presence, generous free tier, HTTPS by default.

## Options considered

### Option 1 — Cloudflare Pages
- **Pros:** meets 1–5; strong global edge; previews per branch; headers fully
  configurable; free tier comfortably covers Phase 1–2; adjacent Workers runtime is a
  natural future home for the first-party telemetry collector (ADR-005) on the same
  vendor without new trust surface.
- **Cons:** vendor console features shift; build-minute limits (mitigated: we can deploy
  prebuilt artifacts from CI, which REL-002 prefers anyway).

### Option 2 — Vercel
- **Pros:** best-in-class DX, previews.
- **Cons:** analytics/telemetry features are default-adjacent and must be verifiably off
  (PRIV-003 diligence per release); free-tier commercial-use terms are murkier for a
  commercial product; costs climb early.

### Option 3 — Netlify
- Similar profile to Vercel; weaker edge story; same PRIV diligence burden.

### Option 4 — S3/R2 + CloudFront/CDN by hand
- **Pros:** maximal control.
- **Cons:** we hand-build previews, atomic rollback, and header management — undifferentiated
  ops work with real misconfiguration risk (SEC-001), against COD-1 (boring technology).

## Decision

**Static hosting on a CDN with the properties above; Cloudflare Pages as the recommended
vendor.** Final vendor selection is the owner's call at ratification (account ownership,
billing, jurisdiction preferences).

## Consequences

- Deploy pipeline (REL-002) targets "upload prebuilt artifact + promote", keeping us
  vendor-portable by construction; no host-specific APIs in application code.
- A release-gate checklist line verifies no host-injected scripts in served HTML
  (PRIV-003) after every vendor-side change.
- **Revisit triggers:** first server-side need (telemetry collector — ADR-005), traffic
  costs, or vendor policy changes affecting children's-product compliance.
