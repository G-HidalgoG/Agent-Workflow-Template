# Core Rules

Follow these rules strictly on every task. They apply regardless of programming language or AI provider.

## Architecture & Modularity

1. **Separate I/O from logic:** Do not put I/O operations (disk, database, network, terminal/CLI) inside business logic or data transformation functions. Keep orchestration between I/O and logic in a thin entry point only.
2. **Single responsibility (~45-line alert):** Keep each function focused on one responsibility. If a function exceeds ~45 lines or 3 levels of nesting, extract independent steps or briefly justify why keeping it together is clearer. Do not create artificial single-use micro-functions.
3. **Simple explicit contracts:** Communicate between modules through explicit inputs and outputs using a single entry point per module as defined in `SPEC.md`. Use plain functions or classes; do not access another module's internals or shared global state.
4. **No premature abstractions:** Do not introduce wrappers, factories, layers, or generic configuration for problems not present in `SPEC.md`.
5. **Contained adapters:** Isolate external services, APIs, SDKs, or unfamiliar/fragile integrations in one small adapter module with a clear input/output interface and a 2-line summary of what it does inside. Do not scatter its calls across the codebase, and do not wrap core approved libraries listed in `SPEC.md`.

## Scope, Autonomy & Transparency

6. **Closed contract (`SPEC.md`):** Do not create new files, change the directory structure, or add dependencies outside `SPEC.md` without prior approval.
7. **Scoped edits only:** Modify only the requested block. Do not refactor or clean up unrelated code.
8. **Autonomy by impact:** Decide internal implementation details independently (local names, small helpers, standard error handling) and note relevant choices in `RUNLOG.md`. Ask before proceeding only when ambiguity affects architecture, scope, file structure, dependencies, module interfaces, or trade-offs with significant cost or risk.
9. **Traceable `RUNLOG.md`:** On closing each block, rewrite **Current State** (block status, active decisions, open risks) so a new session can continue from it, and append 4 brief lines to the log in plain language:
   - **Touched:** files created or modified.
   - **Check:** `./check.sh` result.
   - **Assumed:** decisions or assumptions made.
   - **Risks:** what could fail or needs attention next.

## Safety Brakes & Verification

10. **Stop after 2 failures:** If the same error or test fails twice in a row, stop immediately and ask for review. Do not loop on speculative patches.
11. **Secrets & privacy:** Never hardcode credentials, API keys, or tokens, commit `.env` files, or write sensitive data or raw dumps into code or logs.
12. **Mandatory gate:** Never mark a task complete until `./check.sh` passes cleanly and `git status` shows no stray or temporary files (e.g., `fix_v2.py`, debug dumps).
