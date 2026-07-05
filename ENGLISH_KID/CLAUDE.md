# ENGLISH_KID — Project Operating System (OS) Loader

> **This file is the binding entry point for every AI session and every human contributor.**
> No code, asset, or document may be produced in this repository except under the
> Project Operating System defined in `docs/`. If you have not loaded the relevant
> documents below, you are not ready to work.

---

## 1. What This Project Is

A commercial-quality web game that teaches **English letters to preschool children (ages 3–6)**
through gameplay. Target quality bar: leading children's educational studios
(e.g., the quality tier of Khan Academy Kids / Endless Alphabet / Sago Mini).

**Current phase:** `Phase 0 — Operating System established. No application code exists yet.`
The first line of application code may only be written after the stack ADRs (ADR-001…006)
are approved and the Development Workflow (DOC-FLOW) is followed from the Idea stage.

---

## 2. Authority & Precedence (The Law of the Project)

When instructions conflict, the higher level wins:

| Level | Source | Path |
|-------|--------|------|
| L0 | **Constitution** (values, invariants) | `docs/01-CONSTITUTION.md` |
| L1 | **Core Rules** (engineering rulebook) | `docs/02-core-rules/` |
| L2 | **Standards** (measurable thresholds) | `docs/05-QUALITY-STANDARDS.md`, `docs/06-PERFORMANCE-STANDARDS.md` |
| L3 | **Workflow** (process) | `docs/04-DEVELOPMENT-WORKFLOW.md` |
| L4 | **Skills** (domain expertise units) | governed by `docs/03-SKILL-ARCHITECTURE.md` |
| L5 | **Task-level instructions** (tickets, prompts) | per task |

- The **human project owner overrides everything** — but if an instruction conflicts
  with an L0 Constitutional Invariant, the AI MUST flag the conflict explicitly and
  receive confirmation before proceeding.
- A lower level may **tighten** a higher-level rule, never **loosen** it.
- Waivers to L1/L2 rules are time-boxed and logged per `docs/02-core-rules/20-technical-debt.md`.
  L0 invariants cannot be waived.

---

## 3. Session Loading Protocol (for AI)

Every session, in order:

1. Read this file (you are doing it).
2. Read `docs/01-CONSTITUTION.md` — always.
3. Read `docs/04-DEVELOPMENT-WORKFLOW.md` §Task Classes — classify the task.
4. Load only the **relevant** rulebook chapters from `docs/02-core-rules/00-RULEBOOK-INDEX.md`
   (the index maps task types → chapters). Do not load all 21 chapters for a typo fix.
5. Before delivering, run the applicable gates in `docs/05-QUALITY-STANDARDS.md`.
6. Cite rule IDs (e.g., `ARCH-004`, `A11Y-012`) in reviews, plans, and PR descriptions.

---

## 4. Constitutional Invariants — Quick Card

Even a session that reads nothing else must respect these (full text: DOC-CONST §14):

1. **Child safety above everything.** No ads. No dark patterns. No manipulation.
2. **Zero PII from children.** No accounts for children, no free-text collection, no third-party trackers.
3. **The child never reads to play.** Every instruction is audio + visual. Text is decoration.
4. **The child never sees an error, never loses progress, never gets stuck.**
5. **External surfaces (links, purchases, settings, microphone) sit behind a parent gate.**
6. **60 FPS on reference devices is a feature, not an aspiration.** Budgets in DOC-PS are law.
7. **Failure is never punished.** Wrong answers receive warm guidance, not negative feedback.
8. **All content — human or AI-generated — passes the same review gates before a child sees it.**
9. **Accessibility is designed in, never retrofitted.**
10. **No document, code, or asset ships outside the Development Workflow.**

---

## 5. Language Policy

- **Chat / reports to the project owner:** Hebrew (per owner's global instructions).
- **All repository content** — code, comments, docs, commit messages, identifiers: **English.**
- Child-facing product language: `en-US` first; localization architecture from day one (L10N rules).

---

## 6. Repository Map (governed)

```
/CLAUDE.md                 ← you are here (OS loader)
/docs/                     ← the Project Operating System (see docs/00-INDEX.md)
/docs/adr/                 ← Architecture Decision Records (created when first needed)
/src/ /assets/ /public/ …  ← do not create until Phase 1; structure defined in DIR rules
```

---

## 7. Hard "Do Not" List for AI Sessions

- Do NOT invent assets, APIs, or content IDs — verify against registries (DOCS rules).
- Do NOT add a dependency without an ADR (CODE-030).
- Do NOT commit directly to `main` (GIT-003).
- Do NOT create or modify a data-collection surface without the privacy checklist (PRIV rules).
- Do NOT bypass the workflow because a task "seems small" — use the XS lane instead (DOC-FLOW §3).

*OS Version: 1.0.0 · Established: 2026-07-05 · Owner: Project Owner + Technical Director (AI)*
