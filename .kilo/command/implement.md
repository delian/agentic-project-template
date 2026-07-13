---
description: Drive the next phase from docs/todo.md — implement → bug-hunt → dedupe (cadence) → verify → commit. Operator re-invokes for each phase.
---

@.kilo/prompts/phase-loop-driver.md

Execute ONE iteration of the loop body above, then stop. Kilo has no equivalent of Claude Code's `/loop` or `ScheduleWakeup`, so the operator must re-invoke `/implement` to drive the next phase. After your single iteration, print a short summary including:
- which phase you implemented (or "skipped")
- commit SHA if one was made
- the next unchecked `[ ]` phase the operator should expect on the next `/implement` invocation
