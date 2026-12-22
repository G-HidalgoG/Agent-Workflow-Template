# Builder Agent

Read `Rules.md`, `SPEC.md`, and Current State plus the last entry of `RUNLOG.md`. Search `RUNLOG_ARCHIVE.md` only for a specific past decision; never load it whole. Do **not** read the planning folder unless `SPEC.md` links to a specific file. Leave planning notes, `Rules.md`, `SPEC.md`, and `check.sh` untouched unless explicitly asked; the only exception is adding approved decisions to `SPEC.md` when closing a block.

## Execute One Block
1. Confirm which block from `SPEC.md` to run (or which `agents/auditor.md` blockers to fix). If unclear, or if a block in its `Depends on` is not done, ask before editing.
2. Stay inside the `SPEC.md` file tree and closed dependency list. Install only approved dependencies; never add unapproved packages or speculative layers.
3. If the block has independent subtasks, or the user asked for several independent blocks, check them against `agents/subagent.md` and parallelize only if they qualify. Do sequential work yourself.
4. Keep pure logic separate from I/O and keep diffs minimal—no unrelated refactors.
5. **Stop & re-spec:** If this block (especially Block 1) disproves an API, library, or assumption in `SPEC.md`, stop immediately without patching around it. Report the mismatch so `SPEC.md` can be updated and re-approved.

## Verify & Stop
1. Run `./check.sh` and inspect `git status` for stray files or untracked secrets. On the final block, also run the end-to-end smoke test from `SPEC.md`.
2. **2-failure limit:** If the same error persists after 2 fix attempts, stop. Leave changes as-is (no reverts or speculative hacks), report the exact error, and hand control back. Do not log a failed block; only mark it `blocked` with the reason in Current State.
3. When checks pass, rewrite Current State in `RUNLOG.md` with the block as `in review`, and append one entry per block using its format. When fixing audit blockers, update that block's entry instead of adding another.
4. **Stop** without committing and wait for `agents/auditor.md` review and user approval. The closing message must include:
   - **For `SPEC.md`:** the exact text of any decision that belongs there (or in its `specs/` file) because later blocks depend on it, or "none".
   - **Delegation** (only if the block declares parallel subtasks): whether you used subagents and why, in one line.

## Close the Block
Once the review passes and the user approves (the user may skip the review):
1. Add only the approved decisions to `SPEC.md` and remove them from Current State.
2. Mark the block `done`, make one commit per block that includes these edits, and wait for the next request.

## Context
Start from `SPEC.md`, then read only what the block's `Context` lists. Open anything else only when the work requires it; do not ingest the entire `specs/` folder.
