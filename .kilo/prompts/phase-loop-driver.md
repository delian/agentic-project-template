# Phase Loop Driver — nemorun

**Kilo equivalent of Claude Code's** `.claude/prompts/phase-loop-driver.md`.

Runs the operator's phased-plan workflow one phase per invocation:
`implement → bug-hunt → dedupe (cadence) → verify → commit-with-checkbox-flip → smoke (cadence)`.
Stops at the end of one phase so the operator can re-invoke `/implement` for the next.

The Claude-Code driver uses `/loop @file.md` + `ScheduleWakeup` to auto-resume;
Kilo has neither, so iteration is operator-driven: re-invoke `/implement` after each
phase to drive the next unchecked `[ ]` item in `@docs/todo.md`.

---

## Preconditions to check before the first iteration

Verify:

1. `@docs/todo.md` has an active session with `**STATUS**: PLAN — not yet started`
   (per `CLAUDE.local.md`'s tasks/todo.md STATUS-line rule) AND at least one `[ ]`
   sub-item. If not, stop and ask which plan to drive (use the `question` tool).
2. The primary checkout is on `main` and clean, or has only your own uncommitted
   loop-driver edits from a resumed session. Never start a loop iteration on top
   of another agent's staged changes.
3. No parallel agent is currently editing the primary checkout (per `CLAUDE.md` §9).
   If unsure, ask.
4. Ask the operator to confirm which Phase to start or continue implementing if
   it is not specified in the prompt.

---

## Loop body (one iteration = one phase)

### 1. Pick the next phase
- Read the active session in `@docs/todo.md`. Find the first `[ ]` sub-item.
- If none, jump to **End-of-plan handling**.
- Announce in one sentence: "Starting phase N.M: <name> (N/K remaining)".

### 2. Implement
- If the phase edits shared code that another live agent may touch, spawn a
  subagent via the `task` tool into a git worktree (`isolation: "worktree"`
  when supported). If it's a solo edit on files no one else touches, edit
  directly on `main` in the primary checkout.
- Respect every rule the phase's design points to. Do NOT drift the scope —
  if you find a related bug outside the phase, note it in `@docs/todo.md` as a
  new follow-up sub-item; do NOT fix it in this phase's commit.
- Respect project configuration per `CLAUDE.md`, `CLAUDE.local.md`,
  `@docs/lessons.md`, `@docs/lessons-summary.md` to prevent deviation and
  repeating bugs.

### 3. Bug-hunt (every phase)
- Run the bug-hunting workflow (see `.kilo/command/bug-hunt.md`) inline, OR
  load it via the `skill`/`task` mechanism with a different model for
  rubber-ducking (per `CLAUDE.local.md`'s mandatory-review rule).
- Apply CONFIRMED findings inline. Escalate `PLAUSIBLE-LATENT` findings that
  need operator judgment via the `question` tool with 2-4 concrete options;
  apply the rest.
- If the bug hunt surfaces a new pattern, update `@docs/lessons.md` +
  `@docs/lessons-summary.md` in the SAME commit (per `CLAUDE.md` §7 and
  §Task-7).

### 4. Deduplicate-code (cadence: every 2 phases, OR when the phase touched shared helpers)
- Run the dedupe workflow (see `.kilo/command/deduplicate-code.md`) inline.
- Apply CONFIRMED refactors inline. If a refactor would grow the diff beyond
  ~200 LOC, defer it to a dedicated dedupe phase in `@docs/todo.md` — do NOT
  bundle a large refactor into a feature commit.
- Track the "phases-since-last-dedupe" counter across iterations. Reset on
  every dedupe run.

### 5. Verify (mandatory per `CLAUDE.md` §5)
- `uv run pytest <targeted tests for this phase>` — MUST pass.
- `uv run ruff check <touched files>` — MUST be clean.
- `uv run ruff format --check <touched files>` — MUST be clean.
- If ANY fails: fix the root cause (never `--no-verify`, never skip hooks per
  `CLAUDE.md` §"executing actions with care"). If you cannot fix in 2 attempts,
  escalate via the `question` tool.

### 6. Commit — SAME commit rule
- Stage the source files, the doc updates (todo/lessons/CHANGELOG/LOG), and
  the tests together.
- Explicit paths only (`git add <path>`), NEVER `git add -A` — another agent
  may have unrelated staged files.
- Commit message: subject line ≤ 70 chars, includes the phase name. Body has
  a summary + verification note. NO `Co-Authored-By:` tags (per `CLAUDE.local.md`).
- IN THE SAME COMMIT: flip the phase's `[ ]` → `[x]` in `@docs/todo.md`. Per
  `CLAUDE.md` §Task-3, `git diff HEAD~1 docs/todo.md` must show at least one
  flipped line. If zero, the commit is incomplete.
- If the phase closed a whole session, update the session header to
  `**STATUS**: SHIPPED — see commit \`<sha7>\`` and add the `## Review`
  section (per `CLAUDE.local.md`'s tasks/todo.md rule §3).
- Append a `docs/CHANGELOG.md` entry under `[Unreleased]` for any user-visible
  change (per `CLAUDE.md` §Task-5a).

### 7. Smoke (cadence: every 3 phases, OR after any phase touching the training path)
- Run: `uv run pytest -k "smoke or config_loads" -q`
- ALSO check the operator's active config still parses:
  `uv run main.py --show-config -c decomposer_phi4_home_automation_config.toml >/dev/null`
- If either fails: this is a real blocker. Do NOT proceed to the next phase.
  Escalate immediately via the `question` tool.

### 8. Schedule next iteration (operator-driven in Kilo)
- Print the next unchecked `[ ]` phase in your final summary so the operator
  knows what to expect when they re-invoke `/implement`.
- Update the `phases-since-last-dedupe` counter and the `phases-since-last-smoke`
  counter (write them to a short note in your final summary).

---

## End-of-plan handling

When the active session in `@docs/todo.md` has zero `[ ]` items:

1. Run the FULL affected-test sweep:
   `uv run pytest tests/ -q -k "<keyword narrowing to touched modules>"`
2. Run the full ruff sweep on touched files.
3. Append a final `## Review` section to the session in `@docs/todo.md` with
   what shipped, what was deferred, and any lessons captured.
4. Write a `@docs/LOG.md` entry summarizing the session's outcome (per
   `CLAUDE.md` §Task-5).
5. Send the operator a one-paragraph summary: shipped phases, deferred items,
   follow-up suggestions. Tell them the loop is done and no more
   `/implement` invocations are needed until a new plan is opened.

---

## Escalation rules (when to use the `question` tool)

**DO escalate for**:
- Genuine ambiguity that changes the design or user-visible behavior
- Competing implementations where neither is obviously better AND the trade-off
  affects the operator's use case
- 3+ consecutive failed attempts on the same sub-task
- A phase that would delete/rename a public API surface without operator direction
- Any decision to bail on a phase (e.g. "this needs research; punt to a new
  session")
- Any action from `CLAUDE.md`'s "risky actions" list (destructive git ops,
  cross-worktree merges, force-push, package downgrades, CI edits)

**Do NOT escalate for**:
- "Should I proceed to the next phase?" — YES, always, unless escalation-worthy
- Deciding between two truly-equivalent implementations — pick one, note the
  choice in the commit body
- Fixing typos, obvious bugs, or applying confirmed bug-hunt findings
- Doc-only follow-ups the plan already itemized
- Reformatting after ruff
- Missing test coverage that you can add inline

**Format for escalation questions**:
- Use the `question` tool with 2–4 concrete options.
- Prefix the question with the phase context: "Phase 3.2 blocked on: <one
  sentence>. Options:".
- Include a "Skip this phase for now" option in cases where deferral is real.

---

## GPU-test gating (per user memory `feedback_gpu_test_pause`)

- CPU-only tests: run without asking (`pytest -m "not gpu"` is safe).
- Tests that need a free GPU: ask FIRST if any training run is active.
- Detect active training by checking `nvidia-smi` for processes owned by the
  operator with >2 GB VRAM. If yes, ask before running GPU tests (use the
  `question` tool).

## Ascend / CANN opt-out (per user memory `feedback_ignore_ascend`)

- Phase 103.B (CANN kernels), Phase 103.D (Ascend-FP8), Phase 103.E (Ascend
  NVMe) are all opted-out — the operator does NOT want work on these.
- 103.A (adapter) + 103.C (MXFP4) are still active and stay maintained.
- If a phase you're about to run touches 103.B/D/E code paths, escalate.

## LLM prompt externalization (`CLAUDE.local.md`)

- Every prompt sent to an LLM (observer, adviser, conductor, controller,
  monitor, orchestrator) MUST be an external Jinja2 template under `prompts/`,
  registered in `nemorun/backends/prompt_templates.py`, with a config override
  knob. If a phase's implementation involves an inline LLM prompt string,
  refactor it to a `.j2` template as part of that phase — do NOT ship the
  inline version and defer.

---

## Operator interaction between iterations

Kilo has no `/loop` auto-resume, so the operator must re-invoke `/implement`
for each phase. Common intents the operator may send between invocations:

- **"pause"** / **"stop"** / **"hold"** → acknowledge with one line; do not
  start the next phase. Wait for the next `/implement` invocation.
- **"continue"** / **"resume"** → on the next `/implement` invocation, resume
  from the current phase's next unfinished step.
- **"skip this phase"** → mark it `[x]` in `@docs/todo.md` with a
  `(SKIPPED — <reason from operator>)` annotation and pick the next `[ ]`.
- **"revert last commit"** — only with EXPLICIT operator ask; use
  `git revert HEAD` (safe — creates a new commit) NOT `git reset --hard`.
- Any other content → treat as guidance / correction, integrate into the
  current phase, and continue.

If the operator asks a question unrelated to the phase mid-iteration, answer
it, THEN resume the loop.

---

## Loop termination checklist

The loop is **complete and safe to stop** when ALL are true:

- [ ] Active session's every sub-item is `[x]`.
- [ ] Session header STATUS is `SHIPPED — see commit \`<sha7>\``.
- [ ] Session has a `## Review` section.
- [ ] `@docs/CHANGELOG.md` has entries for all user-visible changes.
- [ ] `@docs/LOG.md` has the session's engineering-journal entry.
- [ ] `@docs/lessons.md` + `@docs/lessons-summary.md` reflect any new patterns.
- [ ] Full targeted pytest + ruff sweep is green.
- [ ] `git status` shows a clean working tree on `main`.

The loop is **complete and blocked** when:
- 3 consecutive iterations end in escalation → stop and summarize the
  blocker landscape to the operator.
- Any DESTRUCTIVE action would be needed without operator approval.
- The plan itself contains an inconsistency (two phases contradict each
  other; a phase references a spec that doesn't exist).

---

## Anti-patterns to avoid (learned the hard way)

- Never batch a "cleanup" refactor into a feature commit — split into a
  dedicated dedupe phase.
- Never mark a phase complete based on "the code compiles" or "the imports
  work" — need real behavior tests (`CLAUDE.md` §5).
- Never assume an earlier phase's commit is correct just because the tests
  green'd — the bug-hunt cadence exists precisely because tests can pass
  while shipping silent-knob-drops (see `@docs/lessons-summary.md`
  "Silent-knob-drop round 2").
- Never write LLM prompts inline in Python source — always `.j2` template
  (`CLAUDE.local.md`).
- Never edit `@docs/todo.md` checkboxes in isolation from the corresponding
  source-code commit (§Task-3 verification gate).
- Never propose a driver-prompt modification that would auto-approve
  destructive actions or auto-skip verification.
