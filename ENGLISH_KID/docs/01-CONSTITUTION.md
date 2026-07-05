---
id: DOC-CONST
title: Project Constitution
version: 1.0.0
status: Active
authority: L0 — Highest authority in the project
owner: Project Owner (ratifies) + Technical Director (drafts)
last-updated: 2026-07-05
---

# The Project Constitution

## Preamble — why this document exists

Every long-lived product drifts. Features accumulate, shortcuts compound, and the original
intent dissolves into "whatever the codebase currently does." This Constitution exists to
make drift impossible: it fixes the **values** of the project in writing, above any rule,
plan, or line of code. Rules (L1) say *how*; this document says *why* and *never*.

It binds: the project owner's future decisions, every AI session, every human contributor,
every skill, every document, and every commit. When any two artifacts disagree, the one
closer to this Constitution wins.

Each article states its principles as numbered clauses (e.g., `EDU-3`) so that plans and
reviews can cite them precisely.

---

## Article I — Vision (VIS)

**VIS-1.** A world where every 3–6-year-old can fall in love with the English alphabet
through play — regardless of device quality, ability, or family budget.

**VIS-2.** The product we are building is not "an educational app with games bolted on"
nor "a game with flashcards hidden inside." It is a **single crafted experience** in which
the play *is* the learning, indistinguishable to the child.

**VIS-3.** The quality reference is the top tier of the industry: if a screen, sound, or
interaction would look out of place in a flagship children's studio title, it does not ship.

## Article II — Mission (MIS)

**MIS-1.** Ship a web game in which a preschooler, after a one-time parent setup of under
two minutes, can play **entirely unassisted** and measurably progress from letter
unfamiliarity to letter mastery (recognition → naming → sound → application).

**MIS-2.** Run flawlessly on the devices children actually have — hand-me-down tablets and
mid-range phones — at 60 FPS, loading fast, working offline after first visit.

**MIS-3.** Earn the trust of parents through radical safety: zero data exploitation, zero
manipulation, zero advertising — trust is the business model's foundation, not a marketing line.

**MIS-4.** Build the engineering system (this OS) such that the project can scale to
hundreds of levels, dozens of mini-games, multiple contributors, and AI-generated content
**without quality decay**.

## Article III — Product Philosophy (PRO)

**PRO-1. Two users, one loyalty.** The child is the user; the parent is the customer.
When their interests conflict, the child's wellbeing wins (e.g., we cap session mechanics
that maximize engagement at the cost of healthy usage).

**PRO-2. Respect the child's attention; never harvest it.** No streaks that punish absence,
no FOMO mechanics, no infinite reward loops, no notifications nagging a child to return.
The game is delighted to see the child; it never begs.

**PRO-3. Short, complete, satisfying sessions.** The product is designed around 5–15 minute
sessions that end with a sense of completion. A graceful "see you soon" moment is a feature.

**PRO-4. Every screen earns its place.** If a screen, popup, or step does not serve
learning, play, or safety, it is removed. Menu depth for a child is a defect.

**PRO-5. The delight bar.** "Does it work?" is the floor. The shipping question is:
*"Would a world-class children's studio be proud of this?"*

**PRO-6. Parents get truth.** The parent area reports real learning progress in honest,
plain language — never inflated metrics designed to flatter the purchase.

## Article IV — Educational Philosophy (EDU)

**EDU-1. Mastery-based, not content-based, progression.** A child advances because a skill
is demonstrated (across contexts and time), not because a level was completed once.
The curriculum model tracks per-letter skill states: *exposed → recognizes → names →
knows sound → applies*.

**EDU-2. Multi-cue letter knowledge.** Every letter is taught through its shape (upper and
lower case), its name, its primary sound (phonics), and anchor vocabulary — because
transfer, not memorization, is the goal.

**EDU-3. Spaced repetition disguised as play.** Previously mastered letters resurface
naturally inside new games. Forgetting curves are an engineering input.

**EDU-4. Errors are information, never failure.** A wrong answer triggers scaffolded help
(highlight, model the answer, reduce choices) — never a buzzer, never a lost life, never
a sad character. The child cannot lose.

**EDU-5. Difficulty adapts invisibly.** The engine adjusts choice count, distractor
similarity, and pacing based on the child's performance. The child never sees a
difficulty setting.

**EDU-6. Evidence over intuition.** Learning claims are validated by playtests and
(privacy-safe) telemetry. When data and design intuition conflict, we investigate;
we do not guess.

**EDU-7. One instruction at a time.** Cognitive load for a preschooler is a hard budget:
one goal per screen, one new concept per session segment.

## Article V — Game Philosophy (GAM)

**GAM-1. Mechanics serve learning; juice serves motivation.** Every mechanic maps to a
learning objective. Every celebration reinforces the *learned thing*, not just the tap.

**GAM-2. Variety on a stable core.** Dozens of mini-games, one shared learning engine,
one progression system, one save model. Mini-games are content-driven modules, not
bespoke products.

**GAM-3. Reward effort and progress, not only correctness.** Trying is celebrated;
mastery is celebrated more; there is no state of "losing."

**GAM-4. Characters are guides, not decorations.** The guide character models the task,
reacts warmly, fills silence, and rescues stuck moments. It never mocks, rushes, or shames.

**GAM-5. Celebration is proportional and skippable.** Big wins get big moments (≤ a few
seconds); repeated wins get variated, shorter moments. The child (or a tap) can always
move on.

**GAM-6. No fail states, only retry-with-help.** The loop is: attempt → feedback →
scaffold → success. Every child reaches success in every activity, with the scaffolding
depth being the adaptive variable.

**GAM-7. Randomness delights, never decides.** Random variation makes the world alive;
it never determines whether a child can progress.

## Article VI — UX Philosophy (UXP)

**UXP-1. Audio-first, zero reading.** The player cannot read. Every instruction, every
choice, every feedback exists as voice + visual demonstration. On-screen text exists for
the parent and for print exposure — never as the only channel.

**UXP-2. Giant, forgiving, honest touch targets.** Preschool fine motor control is a
design constraint: oversized targets, generous hitboxes, no precision gestures, no
double-tap, no long-press, no multi-touch requirements.

**UXP-3. Instant acknowledgment.** Every touch on anything produces a response within
100 ms — even non-interactive elements respond playfully. Dead screens teach helplessness.

**UXP-4. The child can never get stuck.** Idle detection triggers escalating gentle help
(guide repeats instruction → demonstrates → highlights the answer). Home is always one
consistent, safe tap away.

**UXP-5. Predictability builds independence.** Navigation elements live in fixed positions
with fixed meanings across the entire product. Surprise belongs in content, never in navigation.

**UXP-6. Interruption-proof by design.** A tablet gets grabbed, a browser gets closed,
a sibling taps the screen. State autosaves continuously; resuming lands the child in a
safe, familiar place with zero lost progress.

**UXP-7. Adult surfaces are gated and boring.** Settings, links, purchases, and data
controls live behind a parent gate and use adult UX conventions. The child-facing world
contains zero exits.

## Article VII — Performance Philosophy (PER)

**PER-1. Performance is a pedagogical requirement.** Lag between action and feedback
breaks the cause-effect learning loop for a preschooler. 60 FPS and <100 ms feedback are
part of the curriculum delivery, not a technical nicety.

**PER-2. We build for the floor device.** Budgets are set against the cheapest, oldest
device tier we support (DOC-PS Tier C) — because that is the device the youngest child
in the family inherits.

**PER-3. Budgets are law, set once, changed deliberately.** Numeric budgets live in
DOC-PS. Exceeding a budget blocks release; changing a budget requires an ADR.

**PER-4. Degrade beauty, never function.** Under pressure the game reduces particles,
resolution, and effects — it never drops input responsiveness, audio instructions, or
learning content.

**PER-5. Loading is UX.** Anything over one second of waiting gets progress truthfulness
and something delightful to look at; anything over three seconds is an engineering defect
to fix, not a spinner to decorate.

## Article VIII — Accessibility Philosophy (ACC)

**ACC-1. The mission includes every child.** Visual, auditory, motor, and cognitive
differences are design inputs from day one. Accessibility retrofits are constitutionally
forbidden — it is designed in.

**ACC-2. Dual coding always.** Every meaningful signal exists in at least two channels
(visual + audio; color + shape/motion). Color alone never carries meaning.

**ACC-3. No time pressure by default.** Timed challenges are opt-in play modes, never
gates to progression.

**ACC-4. Calm by choice.** Reduced-motion, reduced-stimulation presentation is a supported
mode, honored from the first build (`prefers-reduced-motion` and an explicit parent setting).

**ACC-5. WCAG 2.1 AA is the floor, child-specific research is the target.** Where WCAG
(written for adults) under-specifies for preschoolers — touch target size, instruction
pacing, contrast in playful art — our own stricter standards (A11Y rules) apply.

## Article IX — Coding Philosophy (COD)

**COD-1. Boring technology, exciting product.** We choose mature, well-documented tools
and spend our innovation budget on gameplay and pedagogy, not on novel infrastructure.

**COD-2. Clarity beats cleverness.** Code is read by future contributors and AI sessions
with zero context. If it needs a comment to explain *what* it does, it needs a rewrite.

**COD-3. The core is sacred and pure.** Learning logic, progression, and curriculum live
in a pure TypeScript domain with no engine, DOM, or framework imports — fully testable,
fully portable (future mobile apps inherit it unchanged).

**COD-4. Content is data, never code.** Letters, levels, vocabulary, VO scripts, and
mini-game configurations are schema-validated data. Adding content must never require
touching engine code.

**COD-5. The engine lives at the edges.** Rendering engines and frameworks are adapters
around the core, replaceable without rewriting the product's brain.

**COD-6. Strictness is kindness.** TypeScript strict mode, exhaustive checks, zero-warning
linting — the machine catches what tired humans and confident AIs miss.

**COD-7. Deleted code is the best code.** Small modules, tests that enable fearless
deletion, and no speculative abstractions (rule of three).

## Article X — AI Collaboration Philosophy (AIC)

**AIC-1. The OS manages; the AI executes; the human owns.** AI sessions are the workforce
and are expected to operate at senior level — *because* the OS gives them the context,
rules, and gates that a senior carries in their head.

**AIC-2. Statelessness is designed for.** Every AI session starts with amnesia. Therefore:
`CLAUDE.md` loads the OS, registries are single sources of truth, decisions live in ADRs,
and nothing important exists only in a past conversation.

**AIC-3. AI must cite, not vibe.** Plans, reviews, and waiver requests cite specific rule
IDs and constitution clauses. "It's best practice" is not an argument in this repository.

**AIC-4. AI output is never self-certifying.** AI-generated code passes the same gates as
human code; AI-generated *content* additionally requires human child-safety and pedagogy
sign-off before a child can see it (Invariant 8).

**AIC-5. Hallucination controls are procedural.** APIs are verified against documentation;
asset references are verified against the asset registry; content IDs against content
registries. Inventing a reference is a gate failure, not a small mistake.

**AIC-6. The OS learns.** When an AI session discovers a rule gap, ambiguity, or
contradiction, it must propose an amendment (DOC-CONST §15) rather than silently
working around it.

## Article XI — Scalability Philosophy (SCA)

**SCA-1. Scale through contracts, not heroics.** Hundreds of levels → content pipeline
with schemas. Dozens of mini-games → one Game Module Contract. Multiple contributors →
ownership boundaries and gates. Growth must never require re-architecture of the core.

**SCA-2. Everything that will be numerous is a registry.** Letters, games, assets, events,
strings, VO lines: each lives in a validated, diffable registry from the first instance —
because instance #2 always arrives.

**SCA-3. Portability is preserved, not promised.** Future mobile apps (web-view/Capacitor
path) and future multiplayer must remain *possible*: the pure core (COD-3), server-neutral
save schema, and globally unique IDs are maintained even while those futures are unbuilt.

**SCA-4. Localization-ready before localization.** Locale-keyed strings, VO-as-content,
and layout tolerance exist from the first screen, even while `en-US` is the only locale.

## Article XII — Maintainability Philosophy (MAI)

**MAI-1. Documentation lives with code and changes with it.** A change that invalidates a
document is incomplete until the document is updated (same PR).

**MAI-2. Decisions are recorded, not remembered.** Any decision that would surprise a
future contributor gets an ADR: chosen option, rejected options, and why.

**MAI-3. Debt is visible, priced, and repaid on schedule.** Technical debt is registered
(DEBT rules), carries an interest estimate, and gets a fixed share of ongoing capacity.
Hidden debt is a process violation.

**MAI-4. The OS is a living product.** These documents are versioned, amended through a
defined process, and audited quarterly for staleness. An outdated rule is worse than no
rule — it teaches people to ignore the rulebook.

**MAI-5. Post-release bugs teach the system.** Every escaped defect gets a brief escape
analysis: which gate should have caught it, and what rule or check is added so the *class*
of bug cannot escape again.

---

## §13 — Priority Order for Conflicts

When legitimate values collide inside a decision, this is the tiebreaker order:

1. **Child safety & privacy**
2. **Legal / compliance (COPPA, GDPR-K)**
3. **Learning integrity** (does the child actually learn?)
4. **Child experience** (joy, clarity, no frustration)
5. **Stability** (no crashes, no lost progress)
6. **Performance budgets**
7. **Development velocity**
8. **Aesthetic polish beyond the quality bar**

A lower item may never be bought by sacrificing a higher one.

## §14 — Constitutional Invariants (non-waivable)

1. No advertising of any kind in child-facing surfaces. Ever.
2. No dark patterns, engagement traps, or psychological manipulation of children.
3. No collection of child PII; no child accounts; no third-party trackers in the child surface.
4. Every child-facing instruction is delivered by audio + visual; reading is never required.
5. The child never sees an error state, never loses progress, and can never navigate somewhere unsafe.
6. Parent gate before: external links, purchases, settings, microphone, data controls.
7. Performance budgets (DOC-PS) are release-blocking.
8. All child-facing content — including AI-generated — receives human review before release.
9. No fail states or punishment mechanics in learning activities.
10. All work follows the Development Workflow; no side doors.

## §15 — Amendment Process

1. **Proposal:** anyone (human or AI) drafts an amendment: motivation, exact text change,
   impact on existing rules/documents, migration needs.
2. **Review:** Technical Director reviews for internal consistency (no rule may contradict
   an invariant; cross-references updated).
3. **Ratification:** the Project Owner approves. L0 changes require explicit owner approval
   in writing; L1–L3 changes may be batch-approved.
4. **Versioning:** semver bump on the document and the OS version; changelog entry appended.
5. **Propagation:** dependent documents updated in the same change; skills re-validated
   against the new text (DOC-SKILL §9).

*Ratified 2026-07-05 as OS v1.0.0 — pending Project Owner's confirmation of stack ADRs before Phase 1.*
