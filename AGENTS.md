# Agent Entry Point

Read `Rules.md` before any task; it holds the project rules. Then follow only the file that matches the request:

| Request | Follow |
| --- | --- |
| Start or plan the project (no root `SPEC.md` yet) | `01_Discovery.md` |
| Fix a bug, add a feature, or change the approved spec | `02_Change.md` |
| Build a block, fix audit blockers, or close an approved block | `agents/builder.md` |
| Review a block | `agents/auditor.md` |
| Split work across subagents | `agents/subagent.md` |

For questions or small tasks outside this table, answer or act directly within `Rules.md`. If asked to build before `SPEC.md` exists, say so and propose Discovery.

## Context Loading
- If `RUNLOG.md` exists, read its Current State to see where the project stands.
- Start from `SPEC.md`. If it links to files in `specs/`, open only those the task needs.
- Do not preload other workflow files, planning notes, or the whole codebase.
