# Agent Workflow Template

A lightweight template for working with coding agents (like Claude Code) without the project going off the rails. Keeps your own notes separate from what the agent actually builds from.

```text
Rules.md                # Base constraints for the agent
01_Discovery.md         # Initial setup: scope and drafting SPEC.md
check.sh                # Verification script (filled in during Discovery)
.gitignore              # Default ignores (.env, .obsidian/)
templates/
  SPEC.md               # Contract template
  RUNLOG.md             # Block log template
agents/
  builder.md            # Builds one block from SPEC.md at a time
  auditor.md            # Read-only review against SPEC.md and Rules.md
```

## How to use it

1. Copy this repo as your project root. If you have notes (e.g. Obsidian), put them in a `planning/` or `docs/` folder at the root.
2. Tell the agent: `Follow 01_Discovery.md` (mention your notes folder if you're using one). Review and approve `SPEC.md`, `check.sh`, and `.gitignore`.
3. For each block:
   - `Follow agents/builder.md and implement Block N.`
   - `Follow agents/auditor.md and review Block N.`
   - Fix any blockers before committing.
4. If Block 1 breaks an assumption in `SPEC.md`, stop, update the spec, and re-approve before moving on.

## Why only two agents?

Keeping this workflow minimal is a deliberate engineering choice, not a limitation:
- **No context drift:** Adding more agents in a chain introduces lossy summarization (the "telephone game" effect) where subtle constraints get dropped.
- **Shared source of truth:** Both `builder` and `auditor` read directly from the same static artifacts (`SPEC.md`, `Rules.md`, git diffs, and `check.sh` output) instead of passing state through chat.
- **Higher signal-to-noise:** Scoped contexts reduce attention degradation (*Lost in the Middle*) and make verification more predictable.

For very large repositories, you can optionally add a read-only `explorer` role to summarize relevant modules before execution, keeping it out of the default template to avoid unnecessary overhead.
