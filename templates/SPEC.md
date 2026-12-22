# SPEC — [Project Name]

> Active execution contract. Do not modify scope, files, or dependencies without prior approval.
> Link to planning notes using repo-relative paths only (never `[[wikilinks]]`).

## 1. Scope & Done Criteria
- **Goal:** [1-2 lines describing what v1 solves]
- **Done criteria:** [Observable condition that proves v1 works]
- **Out of scope:** [Explicitly excluded features for v1]

## 2. Allowed Baseline & Minimal File Tree
Workflow files allowed by default (do not flag in audits): `AGENTS.md`, `Rules.md`, `01_Discovery.md`, `02_Change.md`, `templates/`, `agents/`, `RUNLOG.md`, `RUNLOG_ARCHIVE.md`, `check.sh`, `.gitignore`, `specs/` (optional), and any planning folder (e.g., `planning/` or `docs/`).

```text
[minimal directory tree for application code and tests]
```

## 3. Modules & Contracts
<!-- If this file exceeds ~200 lines or covers 3+ independent areas, move the detail to specs/ and keep an index here, one line each:
- [Auth](./specs/auth.md) — what it covers; read when touching login or sessions -->
Keep one thin entry point: `[path]`.

| Module | Type (logic / I/O) | Input | Output |
| --- | --- | --- | --- |
| `[path]` | [logic or I/O] | [input] | [output] |

## 4. Dependencies & Adapters
- **Approved libraries (closed list):** [name — purpose]
- **External APIs/SDKs:** [service — adapter module that isolates it, or "none"]

## 5. Blocks
Build one block at a time, in order, unless the user asks to run independent blocks in parallel. Block 1 validates any unverified API or library.

### Block 1 — [Name]
- **Goal:** [what this block delivers or validates]
- **Depends on:** [earlier blocks it needs, or "none"]
- **Context:** [`specs/` files and existing modules to read, or "this file only"]
- **Files:** [files created or modified]
- **Done when:** [observable behavior the tests must cover, besides `./check.sh` passing]
- **Parallel subtasks (optional):** [independent subtasks with disjoint file lists, or "none"]

## 6. Final Smoke Test
- **Run:** [command or steps that exercise v1 end to end]
- **Expected:** [observable result]
