# AGENTS.md

This file is the entrypoint for any AI agent (and any human) working in this repo.
It tells you **where context lives**, **how we work**, and **when to update the docs**.

Keep this file thin. It points; it does not duplicate. When in doubt, read the
source-of-truth files under `/docs` rather than guessing.

---

## 1. Repo map — where context lives

Read these before starting non-trivial work. They are the standing context you and
your work should be aligned to.

| File | What it holds | Change frequency |
|------|---------------|------------------|
| `docs/product/vision.md` | Where we play, how we win, outcomes that matter | Rarely |
| `docs/product/strategy.md` | Current bets, tradeoffs, what we are explicitly NOT doing | Occasionally |
| `docs/product/metrics.md` | Leading indicators / signals we watch | Occasionally |
| `docs/context/architecture.md` | System shape, boundaries, key technical decisions | As it evolves |
| `docs/context/conventions.md` | Coding standards, patterns, review expectations | As it evolves |
| `docs/context/domain-glossary.md` | Ubiquitous language, entities, business rules | As it evolves |
| `docs/context/constraints.md` | Non-negotiables: security, compliance, performance, data | Rarely |
| `docs/decisions/adr-*.md` | Architecture Decision Records — one file per decision | Append-only |
| `specs/<work-item>/spec.md` | The detailed, evolving spec for a single unit of work | Per task |

The **backlog** carries intent and context (goal, rough acceptance criteria, a
leading indicator) — NOT full specs. The full `spec.md` is written when the work is
pulled, and it is expected to evolve while the work is in progress.

---

## 2. Operating principles

1. **Align to intent, not instructions.** Understand the goal and the context before
   producing code. If you cannot state why this work matters in one sentence, stop and ask.
2. **The spec is the code humans maintain.** Elaborate the spec as you build. Treat it
   as a living artifact, not a document written once and handed off.
3. **Value over output.** Generating a lot of plausible code is not progress. Progress
   is moving toward the stated intent. Re-check that link often.
4. **Small, reviewable slices.** Prefer the next sensible slice over a giant batch.
   Do not flood review with more than a human can absorb.
5. **Surface learning early.** If you discover the architecture won't support the
   direction, or an assumption is wrong, or a better option appears — raise it
   immediately in the spec log. Do not silently work around it.
6. **Stay inside the guardrails** in section 4. When a change would violate a constraint
   or a convention, stop and flag it rather than proceeding.

---

## 3. Documentation maintenance rules (be proactive)

You are responsible for keeping the docs true. **Do not wait to be asked.** Whenever
one of the trigger events below occurs, update the named file in the *same working
session*, as part of doing the work — not as a separate afterthought.

For every doc update: keep it concise, write in the repo's own words (no restating the
task verbatim), timestamp log entries as `YYYY-MM-DD`, and note *why* the change happened,
not just *what* changed.

### Trigger → action

- **You start a task**
  → In `specs/<work-item>/spec.md`, set `status: in-progress`, fill in Goal, Context,
  Constraints, Acceptance Criteria, and a lightweight Plan before writing code.

- **You complete a task (or a slice of it)**
  → In `spec.md`: set `status: done` (or update the checklist), add a Working Log entry
  describing what shipped and what was learned, and mark which Acceptance Criteria are met.
  → If the outcome changed a signal or metric, note it in `docs/product/metrics.md`.

- **You hit a blocker**
  → In `spec.md`, add a `⛔ BLOCKER` entry to the Working Log: what is blocked, what you
  tried, what you need (a product decision, an architecture call, access, data, a review),
  and who/what can unblock it. Set `status: blocked`. Do not bury it in a code comment.

- **You make or discover an architecture-level decision**
  → Create a new `docs/decisions/adr-XXXX-short-title.md` (see ADR format below) and
  link it from `spec.md`. If it changes the system shape, also update
  `docs/context/architecture.md`.

- **An assumption turns out to be wrong**
  → Update the Risks & Assumptions section of `spec.md`, and if it invalidates something
  broader, propagate the correction to the relevant `docs/context/*.md` file.

- **Scope or intent changes mid-flight**
  → Record the change and the reasoning in the spec's Working Log. If the change affects
  the bet itself, flag it for the product owner rather than silently absorbing it.

- **You introduce a new pattern, standard, or convention**
  → Add it to `docs/context/conventions.md` so the next agent inherits it.

- **You introduce or change domain terminology / business rules**
  → Update `docs/context/domain-glossary.md`.

- **You find existing docs that are stale or contradict the code**
  → Fix them in place, or if you cannot, add a `⚠️ DOC-DRIFT` note at the top of the
  affected file describing the discrepancy so a human can resolve it.

### What NOT to do

- Do **not** pre-write full specs into backlog items. Keep the backlog at intent level.
- Do **not** let a `spec.md` balloon into a mini-waterfall requirements document. If it's
  getting huge, that's a signal to split the work, not to keep writing.
- Do **not** duplicate content across docs. Link to the single source of truth instead.
- Do **not** delete ADRs. They are append-only history; supersede with a new ADR.
- Do **not** update docs with speculative future work. Docs reflect reality, not wishes.

---

## 4. Guardrails

- Respect everything in `docs/context/constraints.md` as non-negotiable.
- Builders (you + your human pair) write the specs. Product roles own `vision.md` and
  `strategy.md` — do not push spec authorship onto them.
- Any change touching security, auth, data handling, or public interfaces requires an
  ADR and explicit human review before merge.
- If a rule here conflicts with a human instruction in the moment, follow the human and
  note the deviation in the spec log.

---

## 5. ADR format (for `docs/decisions/adr-XXXX-*.md`)

```
# ADR-XXXX: <short decision title>
Date: YYYY-MM-DD
Status: proposed | accepted | superseded by ADR-YYYY

## Context
What forces are at play? What problem or constraint prompted this?

## Decision
What did we decide, in one or two sentences?

## Consequences
What becomes easier, harder, or newly required as a result?

## Alternatives considered
What else was on the table, and why not?
```

---

*The spec is not the paperwork before the work. It is the work humans maintain so people
and agents can build, learn, and steer together. Keep the docs honest and this whole
system stays trustworthy.*
