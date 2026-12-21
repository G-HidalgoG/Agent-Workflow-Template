# Agent Workflow Template

Lightweight Spec-Driven Development workflow separating human planning (e.g., Obsidian notes) from executable agent contracts.

## Structure
```text
Rules.md                # Core constraints (read in every phase)
01_Discovery.md         # Alignment, audit, and spec drafting
check.sh                # Verification placeholder (configured in Discovery)
.gitignore              # Default exclusions for secrets and .obsidian/
templates/
  SPEC.md               # Empty contract template
  RUNLOG.md             # Empty block log template
agents/
  builder.md            # Implements one SPEC block at a time
  auditor.md            # Read-only diff review against SPEC and Rules
```

## Usage
1. **Copy this repo** as your new project root (optionally drop Obsidian notes in `planning/` or `docs/`).
2. **Discovery:** Tell your agent: `Follow 01_Discovery.md` (mention the notes folder if using one). Approve the drafted `SPEC.md`, `check.sh`, and `.gitignore` edits before anything is saved.
3. **Build loop (per block):**
   - `Follow agents/builder.md and implement Block N.`
   - `Follow agents/auditor.md and review Block N.`
   - Fix any blockers before committing and moving to the next block.
4. **If Block 1 disproves an assumption:** Stop, update and re-approve `SPEC.md`, then continue.
