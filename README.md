# Spec-Driven Development Scaffold

A starting structure for spec-driven development with AI agents. The idea: humans hold
**intent and context** at the top, the backlog carries **intent (not detailed specs)**,
and a detailed **spec is developed at the moment of work** and evolves as you build.

I created this scaffold based on ideas from Yuval Yeret's article
[Is Spec-Driven Development a Step Forward or Back for Product Development?](https://yuvalyeret.com/blog/is-spec-driven-development-a-step-forward-or-back-for-product-development/).

## How to use it

1. **Make it a template.** Push this to GitHub and mark it as a *Template Repository*
   (Settings → check "Template repository"). New projects start via "Use this template".
   No GitHub? Keep the folder locally and `cp -r` it into each new project.
2. **Add your requirements** as `docs/requirements.pdf`.
3. **Kick off** by pasting the prompt from `PROMPT.md` to your agent as-is.
4. **Let context fill in first.** The agent reads `AGENTS.md`, summarizes the PDF back
   to you, flags gaps, and drafts `docs/product/vision.md` + `strategy.md` for review —
   *before* any code.
5. **Pull the first slice.** Only then does a real `spec.md` get created (copy
   `specs/_template/spec.md` into `specs/<work-item>/spec.md`).

## What's in here

```
AGENTS.md                     Entrypoint: repo map, how we work, doc-update rules
PROMPT.md                     The fixed kickoff prompt (no editing needed)
docs/
  product/
    vision.md                 Where we play, how we win, outcomes (agent drafts this)
    strategy.md               Current bets, tradeoffs, what we're NOT doing
    metrics.md                Leading indicators / signals we watch
  context/                    "AI context as a product" — standing context for agents
    architecture.md           System shape, boundaries, key decisions
    conventions.md            Coding standards, patterns, review expectations
    domain-glossary.md        Ubiquitous language, entities, business rules
    constraints.md            Non-negotiables: security, compliance, perf, data
  decisions/
    adr-0000-template.md      Copy this for each architecture decision
  requirements.pdf            <- you add this
specs/
  _template/spec.md           Copy into specs/<work-item>/spec.md when work starts
```

## The one rule that keeps this healthy

Docs reflect reality, in the same session the reality changes. `AGENTS.md` section 3
defines exactly when the agent updates which file (task done, blocker, decision,
invalidated assumption, new convention). Keep that contract and the docs stay trustworthy.

## Keep the scaffold itself alive

When a project teaches you the rules were too loose or too heavy, fix them **in this
template**, not just in that one repo.
