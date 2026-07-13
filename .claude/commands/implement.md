---
description: Autonomously drive the phased plan in docs/todo.md — implement → bug-hunt → dedupe → verify → commit — via /loop
---

Invoke the phase-loop driver against the active session in `docs/todo.md`.

Run: `/loop @.claude/prompts/phase-loop-driver.md`

The driver picks the next `[ ]` phase, implements it, runs `/bug-hunt`, runs `/deduplicate-code` on cadence, verifies with pytest + ruff, commits with same-commit checkbox flip in `docs/todo.md`, runs a smoke test on cadence, and schedules the next iteration. Escalates via `AskUserQuestion` for genuine ambiguity, blocked-3× attempts, or destructive actions. Stops when the session is fully checked, when a real blocker needs a decision, or when the operator says "pause" / "stop".

See [.claude/prompts/phase-loop-driver.md](.claude/prompts/phase-loop-driver.md) for the full driver specification (preconditions, loop body, escalation rules, GPU-test gating, LLM-prompt externalization, operator-interrupt semantics, termination checklist, anti-patterns).

Any argument passed to `/implement` should be forwarded to the driver as extra guidance for the first iteration (e.g. `/implement start from Phase 3.2` or `/implement dedupe cadence: every phase`).
