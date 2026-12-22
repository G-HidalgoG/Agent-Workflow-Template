# Agent Workflow Template

A lightweight template for working with coding agents (Claude Code, Cursor, Codex, etc.) without the project going off the rails. Keeps your own notes separate from what the agent actually builds from.

```text
AGENTS.md               # Entry point: tells any agent which file to follow
Rules.md                # Base constraints for the agent
01_Discovery.md         # Initial setup: scope and drafting SPEC.md
02_Change.md            # Bugs, features, and spec changes after approval
check.sh                # Verification script (filled in during Discovery)
.gitignore              # Default ignores (.env, .obsidian/)
templates/
  SPEC.md               # Contract template
  RUNLOG.md             # Current state and block log template
agents/
  builder.md            # Builds one block from SPEC.md at a time
  auditor.md            # Read-only review against SPEC.md and Rules.md
  subagent.md           # When and how to run work in parallel
```

## How to use it

1. Click **Use this template** (or clone this repo) as your project root. If you have notes (e.g. Obsidian), put them in a `planning/` or `docs/` folder at the root.
2. Tell the agent: `Follow 01_Discovery.md` (mention your notes folder if you're using one). Review and approve `SPEC.md`, `check.sh`, and `.gitignore`.
3. For each block:
   - `Follow agents/builder.md and implement Block N.` (updates `RUNLOG.md` with progress and decisions).
   - In a new session: `Follow agents/auditor.md and review Block N.`
   - Fix any blockers, then approve the block and any decisions `Builder` proposed for `SPEC.md`. It marks the block `done` and commits it.
4. If Block 1 breaks an assumption in `SPEC.md`, stop, update the spec, and re-approve before moving on.
5. For later bugs or features: `Follow 02_Change.md` and describe the change.

## Compatibility

`AGENTS.md` is the shared entry point, so rules load without naming them in each prompt:
- **Codex, Cursor, and most coding agents:** read it automatically.
- **Claude Code:** reads it automatically from v2.1.277 if there is no `CLAUDE.md`. Otherwise, add a `CLAUDE.md` containing `@AGENTS.md`.
- **Gemini CLI:** set `{ "context": { "fileName": "AGENTS.md" } }` in `.gemini/settings.json`.
- **Anything else:** start the session with `Read AGENTS.md`.

## When to use more agents

`Builder` and `Auditor` are the base because building and reviewing benefit from separate contexts. Beyond that there is no fixed number: extra agents must earn their cost.
- **Worth it:** 2+ substantial, independent tasks with disjoint files and fixed interfaces, or a large investigation that reduces to a short summary.
- **Not worth it:** small or sequential work, role-playing (architect, PM, critic), or agents debating each other. Each handoff loses detail and spends tokens.

Subagents get a closed brief, return a short result, and never talk to each other; the main agent integrates and runs `check.sh` once. All agents work from the same files (`SPEC.md`, `Rules.md`, git diffs) rather than passing state through chat. See `agents/subagent.md`.

## Scaling context (`SPEC.md` + optional `specs/`)

This template scales with context density rather than tool complexity:
- **Small projects / rapid iteration:** Keep everything in a single root `SPEC.md` plus a basic `check.sh`.
- **Large projects** (`SPEC.md` over ~200 lines or 3+ independent areas)**:** Turn `SPEC.md` into a short index (core goal, high-level architecture, global constraints) linking to modular files inside `specs/` (e.g., `[Auth](./specs/auth.md)`).

Agents load only `SPEC.md` and the files listed in the block's `Context`. Because everything is plain Markdown with relative links, the `specs/` folder can also be opened and maintained directly as an Obsidian vault without duplicating documentation.

## Memory (`RUNLOG.md`)

- **Current State** (top, rewritten each block): block status, decisions not yet in `SPEC.md`, open risks. Blocks stay `in review` until you approve them; approved decisions move to `SPEC.md`, so this section stays short. A new session can continue from here.
- **Log** (below, append-only): what each block touched and assumed. Old entries move to `RUNLOG_ARCHIVE.md`, which agents search but never load whole.

Why not SQL? Markdown works with any agent, is searchable with `grep`, and shows up in git diffs. A database adds tooling and can drift from the code. If a project ever has thousands of records to query, build an index from the Markdown and keep the Markdown as the source of truth.
