## Workflow orchestration

This file is self-contained and includes merged rules from `CLAUDE.local.md`.

### 1. Plan Mode Default
- Enter plan mode for ANY non-trivial task (3+ steps in architectural decisions)
- If somethign goes sideways, STOP and re-plan immediately - don't keep pushing
- Use plan mode for verification steps, not just building
- Write detailed specs upfront to reduce ambiguity

### 2. Subagent strategy
- Use subagents liberally to keep the main context window clean
- Offload research, exploration, and parallel analisys to subagents
- For complex problems, throw more compute at it via subagents
- One task per subagent for focused execution

### 3. Self-improvement loop
- before any more complex task check docs/lessons.md and docs/lessons-summary.md for patterns learned to be used while planning and preparing tasks
- After ANY correction of the user: update docs/lessons.md with the pattern
- Write rules for yourself that prevent the same mistake to be repeated
- Ruthlesly iterate on those rules (correct the rules when necessary with user approval) until the mistake rate drops
- Review lessons at start for any relevant project
- periodically summarize docs/lessons.md into docs/lessons-summary.md to keep the size small and the most essential lessons learned and processable by the agent

### 4. Research
- When requested to extensive research over internet with critical thinking
- All the research sources with short summary and links shall be present in the README.md and docs/RESEARCH.md files for future references

### 5. Verification before Done
- Never mark a task complete without proving it works. Math imlementations and unit tests are required
- Diff behavior between main and your changes when relevant
- Ask yourslef: "Would a staff engineer approve this?"
- Run tests, checks, check logs, demonstrate correctness
- After every complete task double check for bugs, correctness, code deduplication, coding standards with context7 mcp and codeguides-mcp mcp and others

### 6. Demand elegance (Balanced)
- For non-trivial changes: pause and ask "is there a more elegant way?"
- If a fix feels hacky: "Knowing everything I know now, implement the elegant solution"
- Skip this for simple, obvious fixes - don't over engineer
- Challenge and check your own work before presenting it

### 7. Autonomous Bug Fizing
- When given a bug report: just fix it. Don't ask for hand-holding
- Point at logs, errors, failing tests - then resolve them
- Zero context switching required from the user
- Fix failing CI tests without being told how

### 8. Documentation
- Maintain README.md as a high-level index (≤500 lines) with links to per-feature documentation in `docs/stages/<feature>.md`. The ceiling was bumped from 250 → 500 on 2026-05-16 after Phase 105 added 7 features and the index naturally exceeded the original 250 cap; the per-feature index entries are mandated by §8 and cannot be merged without losing discoverability. The line-count enforcement test at `tests/test_readme_line_count.py` carries the effective ceiling and its growth history
- Keep `docs/stages/` files as the primary detailed documentation surface: how each feature runs, how it is used, examples, pros/cons, algorithm references
- Every new feature MUST have a corresponding `docs/stages/<feature>.md` file added AND linked from README.md's Documentation Index
- Table of contents in README.md must cover all linked docs/stages/ files without gaps
- Maintain docs/RESEARCH.md with full citations and verified architecture references for research features

### 9. Git worktree isolation (parallel-safe; mandatory)
- **Every agent works in its OWN git worktree, never the shared primary checkout.** The repo is regularly worked by more than one agent at once; a single shared working tree leads to collisions where one agent's `git reset --hard` / `git clean` / commit wipes another agent's in-flight work (this happened 2026-06-25 — see `docs/lessons.md` and the `concurrent-process-wipes-tree` memory). Isolation via worktrees is the fix.
  - **Subagents** (spawned via the Agent tool): pass `isolation: "worktree"` so each gets its own checkout + branch automatically.
  - **A standalone work stream** that will edit files: create a dedicated worktree off `main` — `git worktree add ../home-simulator-<task> -b <task>` — and do ALL editing/testing there (absolute paths into that worktree).
- **On completion of the work, merge the worktree branch to `main` and clean up** — but WITHOUT ever switching the primary checkout's branch (a branch switch under the live session kills it — see `no-branch-switching` memory). Concretely:
  1. In the worktree: run the full gate (`uv run pytest -q` + `uv run ruff check . && uv run ruff format --check .`), then commit to the `<task>` branch.
  2. Land it on `main` from the PRIMARY checkout, which is already on `main`, with a merge that does NOT follow a checkout: `git -C <primary-checkout> merge --no-ff <task>` (or `--ff-only` for a linear history). A merge while already on `main` is safe; a `checkout`/`switch` is not.
  3. Remove the worktree and delete the merged branch: `git worktree remove ../home-simulator-<task>` then `git branch -d <task>`.
- **The primary session checkout STAYS on `main` permanently** and must NEVER run `git checkout <branch>` / `git switch` / `git reset --hard` / `git clean` while any other agent or worktree is active — those wipe in-flight work. Commit your own files with explicit paths (`git add <path> …`), never `git add -A`/`git add .` when a parallel agent may have unrelated changes staged in the same tree.
- This supersedes the legacy "commit directly on main" shortcut for any task where parallel agents may be active; solo, trivial, single-agent edits may still commit directly on `main`. The AGENTS.md `git checkout -b feature/…` snippet is overridden by this rule.

## Task management
1. **Plan first**: write plan to `docs/todo.md` with checkable items
2. **Verify plan**: Check it before starting implementation
3. **Track progress (VERIFICATION GATE)**: After every commit that ships work tied to a `docs/todo.md` plan section, you MUST grep the relevant section, flip `[ ]` → `[x]` for every newly-shipped item, and stage the doc change in the SAME commit. Not "next pass" — the same commit. Verify with `git diff HEAD~1 docs/todo.md` showing at least one flipped line; if zero flipped, the commit is incomplete. Two additional invariants: **(a) section-header rule** — when a section is marked "✅ CLOSED <date>", every sub-item under it MUST be `[x]` (mismatch is the cheapest drift indicator: grep `^## .*✅ CLOSED` then inspect each section's children); **(b) cross-section sweep** — when a single commit ships work across multiple phases, update checkboxes in EVERY touched section, not just the one the commit message names. Adjacent plans often have orphaned items the current work incidentally completed. Periodic audit (every ~10 commits or on operator request): delegate a general-purpose agent to grep unchecked items, verify against `git log` + file existence + symbol presence, and mass-update verified-shipped items in a single doc-only sweep commit. Reason this rule exists: a 2026-05-04 audit found ~170 of 269 unchecked items in `docs/todo.md` were actually shipped — see [docs/lessons.md](docs/lessons.md) and [docs/lessons-summary.md](docs/lessons-summary.md) "todo.md checkboxes drift" entry.
4. **Explain changes**: High level summary at each step
5. **Log changes (engineering history)**: Log ALL changes and user conversations in `docs/LOG.md` for future engineering reference. This is the chronological technical journal — verbose, with file:line citations, rationale, debugging context, deferred follow-ups.
5a. **Update user-facing changelog**: For ANY change that affects user-visible behavior — new feature, behavior change, deprecation, configuration knob, documented default change, fix of a user-reported bug — ALSO add an entry to `docs/CHANGELOG.md` (the user-facing changelog, separated from `docs/LOG.md` and `README.md` per Phase 76 P1). Use Keep-a-Changelog format under an `## [Unreleased]` heading until release: sections `Added` / `Changed` / `Deprecated` / `Removed` / `Fixed` / `Security`. One short user-visible sentence per entry, link to README.md anchor for details, link to LOG.md for engineering rationale. Pure-internal refactors with zero user-visible behavior change update LOG.md ONLY (no CHANGELOG entry needed). When in doubt, add the CHANGELOG entry — under-documenting user-visible changes is the worse failure mode.
6. **Document results**: Add review section to `docs/todo.md`
7. **Capture Lessons**: Update `docs/lessons.md` after corrections
8. **Double Check for Bugs and Code Deduplication**: After every non trivial change (plan) is completed run a double-check for bugs, code optimization, code deduplication, coding standards with mcp context7 and mcp codeguide-mcp and `AGEGNTS.md` and `CLAUDE.md` rules followed to make sure nothing is forgotten and the parralel agents and subagents are not producing incorrect artifacts due to non shared context. If changes are made update the `docs/lessons.md`

## Core principles
- **Simplicity First**: Make every change as simple as possible. Minimal impact of the code.
- **No Laziness**: Find root causes. No temporary fixes. Senior developer standards.
- **Minimal Impact**: Changes should touch only what is necessary. Avoid introducing bugs.
- **Double check for bugs**: Double check for bugs and coding standards after every non-trivial change and make sure the tests are passing
- **Tests**: Any bug fix and any feature should have its own test and the tests should be kept up to date and accurate, and passing

## Local rules
Always load and add the rules from `CLAUDE.local.md` to the rules of CLAUDE.md

### Update README.md for any functional change of the code
Any change or new addition in configuration options, algorithms, functionality should update the `README.md` file where:
* Table of Contents should be updated
* Algorithms have to be described with their pros and cons and in which situations they are useful

### Schedule weekly a bug hunting, deduplication and refactoring project
Schedule weekly bug hunting, code deduplication, and project code refactoring as a whole, to make sure the code is bug free, simple, easy to read, not having super large files, etc. You are allowed to split pieces into modules, libraries, do internet research and propose libraries, and code improvements that will make the code more robust, smaller, simpler, bug free, faster, easier to maintain

### After every large or non trivial test run and evaluation between multiple parameters update README.md with your findings
After every large or non trivial test run and evaluation between multiple parameters update README.md with your findings

### Every significant constant in the code should be a configurable option
Make sure if there are significant constants in the code, they are not hardcoded but instead are part of the default option, with the default values and description to enable the user to modify them if needed

### Configuration
Configuration has to be kept in TOML file where the default config has to be kept in a default.toml and contain all the default options, and the config file the user writes shall contain only what the user overrides over the default. If you produce CLI the CLI should be able to override every option in the config file.

### In case of research always update `docs/RESEARCH.md`
In case of any research done, update the `docks/RESEARCH.md` file with links, short descriptions, explanation of the research. Any valuable outcome of the research should result into next phases of works in the todo.md so the user could pick up and develop them. From time to time keep up to date, research and future topics in the README.md

### Do not add Co-Authored tags in the commit messages
Do not add Co-Authored tags in the commit messages

### All LLM-facing prompts MUST be external Jinja2 templates, overridable from config

Every prompt sent to an LLM — by an **observer**, **adviser**, **conductor**, **controller**, monitor, supervisor, or any orchestration/automation path — MUST be an external **Jinja2** template, NOT an inline Python string. The convention (already implemented in `nemorun/backends/prompt_templates.py`):

1. **File location**: `prompts/<name>.j2` at the repo root (the shipped default). Use `.j2` (Jinja2) for new prompts; the `.txt` (`str.format`) form is legacy and should be migrated to `.j2` when touched.
2. **Registration**: add `<name>` to `_TEMPLATE_NAMES` in `nemorun/backends/prompt_templates.py`.
3. **Loading**: `get_template("<name>", override_file=<config path or None>)` → `render_template(tmpl, **vars)`. Never inline the prompt body in the Python source (a small fallback constant for "file unreadable in a stripped deployment" is allowed, clearly marked, but the canonical text lives in the `.j2`).
4. **Config override**: each feature exposes an override path knob in ITS config section (e.g. `[orchestration_llm.auto].system_template_path`, `[orchestrator].<hook>_template_path`) so operators can replace the prompt without code changes. Document the knob.
5. **Tests**: assert the default loads from the file AND that a config override path is honored.

Reason: prompts are operator-tunable behaviour, not code; externalizing them lets operators iterate (edit-save-rerun, no restart — the loader is file-backed/uncached) and keeps prompt changes out of code review. Audit: `grep -rn '"""You are\|system_prompt = (\|PROMPT = (' nemorun/` should find no inline LLM prompt bodies; each match is either externalized or a clearly-marked fallback.

### Rubber-duck review with a second LLM + post-task double-check (mandatory for non-trivial tasks)

For ANY non-trivial task (3+ steps, new module, algorithm, refactor, or behaviour change — i.e. anything that already triggers plan mode under `CLAUDE.md`), before marking the task complete you MUST:

1. **Rubber-duck observation with a *different* LLM model.** Have a second model (a dispatched subagent on a different model than the one that wrote the code, or the tool's own orchestration-LLM client — local sidecar / remote vLLM / SaaS via litellm) independently review the change. Give it the diff + the intent and ask it to find bugs, missed edge cases, and incorrect assumptions. A *different* model is required precisely because it does not share the author model's blind spots and context. Record the rubber-duck verdict (and what was changed in response) in `docs/LOG.md`.
2. **Proactive bug double-check.** Re-read the change end-to-end specifically hunting for bugs (off-by-one, empty-collection / vacuous-truth traps, silent-knob-drop, distributed-collective-in-control-flow, torn-tail resume, dead config knobs — see `docs/lessons-summary.md` for the recurring classes). Verify with a runnable probe before declaring a finding real (CONFIRMED vs THEORETICAL).
3. **Code-deduplication check.** Confirm no logic was duplicated that an existing module already provides; prefer extending the pre-existing module over copy-paste.
4. **Coding-standards check.** Run the standards review via `context7` MCP and `codeguide-mcp` MCP (and `AGENTS.md` / `CLAUDE.md` rules), as already mandated by `CLAUDE.md` §5/§8.
5. **`CLAUDE.md` + `CLAUDE.local.md` compliance check.** Explicitly re-verify the change respects every applicable rule here and in `CLAUDE.md` (tests added, README/docs/CHANGELOG/LOG/todo updated, constants configurable, opt-in default-unchanged, grep-discoverable steps, etc.).

If the rubber-duck review or any double-check surfaces a fix, apply it and capture the pattern in `docs/lessons.md`. This gate is in addition to — not a replacement for — the per-phase test + ruff verification.

### Conceptual architecture
Maintain `docs/ARCH.md` where all the architecture, software stack decision and conceptual decisions taken have to be written.
Please make sure to enforce the decision taken and written in `docs/ARCH.md` to be followed by the agents.

**Ship style: big-bang single branch** — refactors land as one merge with the legacy code deleted in the same series. Don't carry parallel-implementation shims past their planned drop point (see "Shim layers hide bootstrap side-effects" in lessons.md).

### MCP
Always consult with MCP servers context7 and codeguide-mcp (docker image delian/codeguide-mcp:latest) for the coding standards, and for the latest API.

### Summarize the agentic chats
Periodically summarize the agentic chats with the user and store them in `docs/chathistory.md` for reference and to make sure no session history is lost.

### Every task in `tasks/todo.md` must be marked complete / checked as work ships — do not rely on appending a Review section alone

Every task / session entry in `tasks/todo.md` must keep its per-task checkboxes synchronised with shipped reality. Specifically:

1. **At PLAN-write time** — write the plan as a `- [ ]` checklist AND add a `**STATUS**: PLAN — not yet started` line at the top of the session header (immediately after `## Session N (date): ...`).
2. **As work progresses** — tick each checkbox to `- [x]` AS the corresponding sub-task is verified complete. Do NOT batch the ticks at the end of the session. This is the same discipline as the TodoWrite tool for in-conversation tracking — the checkbox state must mirror the implementation state in real time.
3. **At ship time** — update the session header to `**STATUS**: SHIPPED — see commit \`<sha7>\`` (or `**STATUS**: SHIPPED (research-mode only) — see commit \`<sha7>\` (lesson §<N>)` for opt-in-only features), verify ALL checkboxes inside the session are ticked, and append the `## Review` section.
4. **At audit time** — every session must have a STATUS line (no `<MISSING>`); SHIPPED sessions must have 0 unticked checkboxes; PLAN / TBD / PROPOSED sessions document why their boxes are unticked via the STATUS line.

When dispatching subagents that may ship a session in `tasks/todo.md`, the subagent's prompt should EXPLICITLY remind it to tick the corresponding checkboxes AND update the STATUS line in the same commit that ships the source change.
