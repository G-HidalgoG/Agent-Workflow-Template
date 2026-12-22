# Subagent Protocol

Use subagents to run real work in parallel or to keep a large investigation out of the main context. There is no target number: use as many as there are independent tasks, often zero.

## When to Delegate
Delegate only if **all** of these hold:
- Each task is substantial: more than a handful of tool calls.
- No task needs another's result.
- The result fits in a short summary or a contained diff.
- For tasks that write: file lists are **disjoint**, and the interfaces between them are already fixed in `SPEC.md`.

If any condition fails or is in doubt, do the work directly. Never use subagents to role-play (architect, PM, critic), to debate each other, or to double-check your own work.

## Allowed Patterns
- **Explorer (read-only):** Logs, external docs, or large modules that would flood the main context. Returns confirmed facts with file paths and line numbers; no speculative fixes.
- **Worker (writes):** One independent subtask, or one independent block when the user asked for several. Edits only its assigned files.

## Task Brief
Subagents start without the conversation, so the brief must stand alone:
- **Goal:** the result expected and its done condition.
- **Files:** exact files it may edit, or "read-only".
- **Context:** `Rules.md` plus the specific `SPEC.md` sections, `specs/` files, and code to read.
- **Interfaces:** the fixed inputs and outputs it must respect.
- **Return:** a short summary: outcome, files touched, tests run, and assumptions or open issues. No logs or full file dumps.

## Coordination
1. The main agent settles shared files and interfaces first, launches independent tasks together, and integrates the results.
2. Subagents do not talk to each other or spawn others (max depth = 1).
3. A worker that needs another file or finds a wrong interface stops and reports it. The main agent decides; it does not negotiate back and forth.
4. Workers run only the tests for their own files, and never edit `SPEC.md`, `RUNLOG.md`, or `check.sh`, or commit.
5. After integrating, the main agent runs `./check.sh` once for the whole result and updates `RUNLOG.md`. The usual `agents/auditor.md` review follows.

If the tool has no subagents, do the same tasks one after another.
