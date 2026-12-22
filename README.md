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

1. **Create the project.** Click **Use this template** (or clone this repo) as your project root. If you have notes (e.g. Obsidian), put them in a `planning/` or `docs/` folder at the root.
2. **Plan it.** Describe what you want to build, and mention your notes folder if you have one. The agent asks a few questions, then drafts `SPEC.md`, `check.sh`, and `.gitignore` for your approval.
3. **Repeat for each block:** build it, review it in a **new session**, fix any blockers, and approve it. Approving marks the block `done` and commits it.
4. **Change it later.** Report bugs or ask for features in plain language. If the spec has to change, you approve that first.

### What to say

| When you want to | Say something like |
| --- | --- |
| Start a project | `I want to build X. Start with Discovery.` |
| Build a block | `Implement Block 2.` |
| Review it (new session) | `Review Block 2.` |
| Fix what the review found | `Fix the Block 2 blockers:` and paste the findings |
| Approve and close it | `Block 2 passed review. I approve it and the proposed SPEC.md text.` |
| Build in parallel | `Implement Block 3 and split its subtasks across parallel subagents.` |
| Fix a bug or add a feature | `There is a bug: ...` or `I want to add ...` |
| Resume another day | `Where did we leave off?` |

If the agent does not pick up the workflow, name the file: `Follow agents/builder.md and implement Block 2.`

### Your part

The agent stops and waits for you when:
- **The spec needs approval:** check the scope, the file list, and each block's `Done when`.
- **A block is `in review`:** read the audit result and any text proposed for `SPEC.md`. Approve only what you agree with.
- **Something does not fit:** an assumption in `SPEC.md` turns out to be wrong, or the same error persists after two fixes. Decide how to proceed before it continues.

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
