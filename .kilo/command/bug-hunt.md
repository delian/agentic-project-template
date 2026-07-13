---
description: Thorough bug-hunting session — read lessons, hunt + prevent bugs, add regression tests, update lessons docs
---

Analyze the code and do a thorough bug-hunting session. Try to guess problems that might happen and try to prevent and correct them before they happen.

**Start by reading** the lessons in `@docs/lessons.md` per `CLAUDE.md` and `CLAUDE.local.md` as well as the whole `@docs/lessons-summary.md`. Make sure bugs and lessons we learned from before are prevented. Check for repeatable code, coding standards, code that could be deduplicated, bad styles, potential performance issues or performance optimizations. Try to follow the logic of the code and potentially detect, alarm, correct algorithmic mistakes, or issues too, by deeply inferring what the intention of the particular code piece is. You could use rubber-ducking approach with a different LLM model or agent (use the `task` tool with a different `subagent_type` or different model via Agent Manager). The goal is to double check for bugs and catch them before they manifest themselves while keeping the codebase maintainable as well as preventing repeating the same mistakes.

Make sure for the bugs you find to verify that this is a real bug and to create a regression test to prevent it from repeating. Make sure the `docs/lessons.md` is updated and compliant with the requirements after every bug hunting session and `docs/lessons-summary.md` is updated and summarized as well.

Workflow:

1. Read `@docs/lessons-summary.md` and scan `@docs/lessons.md` for relevant prior patterns.
2. Pick a focused area of the codebase (or the files just modified in the active phase).
3. Hunt for: correctness bugs, silent-knob-drops (code that compiles but a config/default is dropped), error-path bugs, race conditions, off-by-one, type-coercion bugs, missing tests, repeated boilerplate.
4. For each CONFIRMED bug: write a regression test FIRST (or alongside the fix) and commit both in the same change.
5. For PLAUSIBLE-LATENT findings that need operator judgment, use the `question` tool with 2-4 concrete options.
6. Update `@docs/lessons.md` with the new pattern and then summarize into `@docs/lessons-summary.md`.
7. Log the session outcome to `@docs/LOG.md` per `CLAUDE.md`
