---
id: AEG-SPEC-13
title: Output Engine
prefix: OUT
version: 1.0.0
status: Active
part-of: AEG-RS
last-updated: 2026-07-05
---

# Subsystem 13 — Output Engine

## Purpose

Approved work still isn't *delivered* work. The Output Engine packages gate-passed
results into production-ready deliverables: right format, right audience, zero duplicated
information, full provenance — the difference between "the diff is merged" and "a
professional shipped this."

## 1. Deliverable Assembly

- **OUT-01 (MUST)** Deliverables are assembled strictly against the Task Profile's
  `deliverables` list and their acceptance criteria (ANA-11). Extra unrequested
  deliverables are flagged, not silently included (scope honesty); missing ones block closure.
- **OUT-02 (MUST)** Every deliverable type has a registered template
  (`templates/` + `registry/taxonomies/artifacts.yaml`): required sections, format,
  audience profile. Deliverables render from templates — free-form output is for
  drafts, never for delivery.
- **OUT-03 (MUST)** Audience profiles govern language and depth:
  - `engineering` — English, precise, rule-citing (repository content).
  - `owner-report` — the owner's language (for the current owner: **Hebrew**, with
    technical identifiers kept LTR in backticks), leading with outcome, no jargon walls.
  - `end-user/public` — pack-defined tone guides.
  One truth, audience-shaped renderings — never diverging facts per audience.

## 2. Deduplication & Consistency

- **OUT-04 (MUST)** No duplicated information across shipped documents: repeated content
  is replaced by a pointer to the single source (MEM-05 discipline applied to output).
  The dedup pass runs before delivery; exceptions (safety-critical quick-cards designed
  for redundancy, like invariant cards) are explicitly registered.
- **OUT-05 (MUST)** Formatting is normalized per template + house style (headings
  hierarchy, table conventions, code-fencing, link style). A deliverable that "looks
  different" from the corpus is a defect even when its content is right — consistency is
  how professionalism reads.

## 3. Provenance, Versioning, Distribution

- **OUT-06 (MUST)** Every deliverable carries its provenance stamp (INV-4): task id,
  contributing skills, models, gates passed, approver, ARS version. For code: in the
  PR/commit trail; for docs: in front-matter; for reports: in a footer.
- **OUT-07 (MUST)** Versioned deliverables (docs, specs, packs) bump per semver with a
  changelog line; regenerated deliverables supersede in place with the prior version
  retrievable (history is never destroyed).
- **OUT-08 (MUST)** Distribution targets are declared per deliverable: repo PR, docs
  tree, owner report channel, release artifact. Delivery to an external/public surface is
  an *irreversible-class* action → approval gate per master §3 (publishing is R2+ by
  definition; a child-facing or paid surface is R3 by pack law).
- **OUT-09 (MUST)** Closure: a task closes only when all deliverables are distributed,
  telemetry written (TEL-01), memory writeback done (MEM-01), and the workspace pruned
  to its final artifact trail. Half-closed tasks are watchdog events.
