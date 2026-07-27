# Kickoff prompt

Drop your requirements file into `docs/requirements.pdf`, then paste the prompt below
to your agent **as-is**. Nothing to edit — the only thing that changes between projects
is the PDF itself.

---

```
This is a new project. Do these things in order:

1. Read AGENTS.md — it's the entrypoint and defines how we work and when
   you update the docs.
2. Read the requirements PDF in docs/requirements.pdf carefully.

Then, before writing any code:
3. Summarize back to me, in your own words: what we're building, who it's
   for, the outcome that matters, the bet (why this is worth doing now),
   the constraints you can find, and anything explicitly out of scope.
4. List any gaps, ambiguities, or contradictions in the requirements, and
   ask me the questions you need answered to state the "why" clearly.
5. Draft docs/product/vision.md and docs/product/strategy.md from the
   requirements for my review — lean, intent not detail.
6. Propose the first sensible slice as a backlog item (goal + rough
   acceptance criteria + one leading indicator), NOT a full spec.

Do not start building until I confirm the vision and the first slice.
```

---

If the PDF is scanned or image-only, add one line:
"the PDF may be scanned; use OCR if the text isn't extractable."

Using Claude Code? Rename `AGENTS.md` to `CLAUDE.md`, or keep both with one pointing
to the other.
