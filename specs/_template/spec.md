---
title: <one-line name of this unit of work>
backlog_item: <link or ID of the backlog item this elaborates>
owner: <builder(s) + agent(s) doing this work>
status: draft        # draft | in-progress | blocked | in-review | done
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# Spec: <work-item name>

> This spec is developed *while* the work is done and is expected to evolve. It is not a
> pre-written requirements document handed over a wall. Keep it lean; if it's ballooning,
> split the work.

## Goal / intent
What outcome are we trying to create, and why does it matter *now*? One paragraph.
If you can't state the "why," pause and align before building.

## Context
The relevant background a builder (human or agent) needs: which part of the system,
which users, which strategic bet this serves, links to related specs/ADRs. Link to
`/docs` sources of truth rather than restating them.

## Constraints & tradeoffs
- Hard constraints (from `docs/context/constraints.md` — security, compliance, perf, data):
- Tradeoffs we are consciously making (and what we're giving up):
- Explicitly out of scope for this slice:

## Acceptance criteria
Directionally clear, checkable statements. Mark them as you go.
- [ ] …
- [ ] …
- [ ] …

## Examples
Concrete inputs → expected outputs, edge cases, or a worked scenario. Examples pin down
intent better than prose. Include the tricky/failure cases, not just the happy path.

## Risks & assumptions
| Assumption | If wrong, then… | Confidence |
|------------|-----------------|------------|
| … | … | high/med/low |

Update this the moment an assumption is validated or invalidated.

## Signals — how we'll know it worked
The leading indicator(s) or behavior change we expect. Ties back to
`docs/product/metrics.md`. A working feature nobody uses is not the finish line.

## Plan / approach (lightweight)
The rough shape of how you'll build it and how much collaboration it deserves
(solo + agent / pair + agent / swarm). Keep this thin — detail emerges at build time.

---

## Working log (living — update proactively)

Append entries as work progresses. Timestamp each. This is where task completion,
blockers, decisions, and mid-flight learning get recorded per the rules in `AGENTS.md`.

- **YYYY-MM-DD** — Started. <what you set out to do>
- **YYYY-MM-DD** — <what shipped / what was learned>
- **YYYY-MM-DD** ⛔ BLOCKER — <what's blocked> · Tried: <…> · Need: <decision / access / review / data> · Unblocked by: <who/what>
- **YYYY-MM-DD** — Assumption "<X>" proved wrong → <what changed>
- **YYYY-MM-DD** ✅ Done — <summary of outcome> · Criteria met: <which> · Learned: <what>

## Decisions to graduate
Anything here that outlives this task should be promoted before closing the spec:
- [ ] New architecture decision → write `docs/decisions/adr-XXXX-*.md`
- [ ] New pattern/standard → add to `docs/context/conventions.md`
- [ ] New/changed domain term or rule → update `docs/context/domain-glossary.md`
- [ ] Metric moved or new signal → update `docs/product/metrics.md`
