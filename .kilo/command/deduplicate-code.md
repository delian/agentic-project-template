---
description: Find and safely refactor duplicated/abstractable code across the whole repo, then update the lessons docs
---

Check every part of the code for code that could be deduplicated and abstracted and proceed with the deduplication in order to make minimize the surface area that could produce bugs. This should be done for every piece of the code, no matter of is it infrastructure, programming language as typescript, python, or even dockerfiles and docker-compose. Always make sure the changes are not breaking the application build and behavior. You are free to refactor the application and move code into modules, libraries during this session. You may run `/bug-hunt` command before deduplication to make sure bugs are double checked and do not affect the deduplication effort.

After the deduplication completes please update (following the `CLAUDE.md` and `CLAUDE.local.md` rules) `@docs/lessons.md` and `@docs/lessons-summary.md` with the lessons learned in order to prevent repeating the same duplications.

Workflow:
1. Read `@docs/lessons-summary.md` for prior dedupe patterns to avoid (e.g. anti-patterns listed there).
2. Run `uv run ruff check .` and `uv run ruff format --check .` first to capture the baseline.
3. Scan the repo with the `grep` and `glob` tools for: copy-pasted function bodies, near-identical TOML sections that could be a `[tool.*.template]`, repeated regex/string parsing, near-identical CLI subcommand boilerplate.
4. Refactor incrementally. Verify after every refactor with `uv run ruff check <files>` and the targeted tests.
5. Per `CLAUDE.md` §"Demand elegance": if a fix feels hacky, refactor to the elegant solution rather than band-aid.
6. Per `CLAUDE.md` anti-pattern: never bundle a large dedupe refactor into a feature commit — split into a dedicated dedupe commit (or a dedicated dedupe phase in `@docs/todo.md`).
7. After every batch: run `uv run pytest -q -k "<affected>"` to confirm behavior unchanged.
8. Update `@docs/lessons.md` + `@docs/lessons-summary.md` with new patterns.
9. Log to `@docs/LOG.md`.
