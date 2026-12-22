# Subagent Protocol (Optional)

The default workflow stays two-agent (`Builder` + `Auditor`). Spawn subagents **only** to isolate context or parallelize independent work—never for sequential role-playing.

## Hard Constraints
- **Max delegation depth = 1:** Only `Builder` (or the user) spawns subagents. Subagents must not spawn other subagents.
- **Keep spawns low:** Do not delegate work you can finish in a few tool calls, and do not use subagents to double-check your own work. If one subagent is enough, use one.
- **Selective source of truth:** Subagents read `Rules.md`, `SPEC.md`, and only the specific `specs/` files linked for their task—never the entire documentation folder.
- **Global gate still applies:** All changes made by subagents must pass `check.sh` and `agents/auditor.md` before completion.

## Allowed Patterns

### 1. Read-Only Explorer
- **When to use:** Investigating logs, external docs, or large modules/notes that would pollute `Builder`'s context window.
- **Permissions:** Read-only. No file edits.
- **Expected output:** A short, factual summary (exact file paths, line numbers, signatures, or confirmed facts). No speculative fixes.

### 2. Scoped Worker (Parallel Execution)
- **When to use:** `SPEC.md` (or a module in `specs/`) defines 2+ independent subtasks touching **disjoint** files.
- **Permissions:** Write access restricted strictly to the explicit file list assigned in the task prompt.
- **Expected output:** Minimal diff + brief list of modified files and any edge cases found.
