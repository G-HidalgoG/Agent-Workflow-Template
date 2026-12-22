# 02 — Change

For bugs, features, or contract changes once `SPEC.md` is approved. Read `Rules.md`, `SPEC.md`, and Current State in `RUNLOG.md`. Classify the request first; if it is unclear whether `SPEC.md` already covers it, ask.

## Bug — the code does not do what `SPEC.md` says
1. Reproduce it with a failing test. If a test is impractical, record the reproduction steps instead.
2. Apply the smallest fix, within the existing files and dependencies. If it needs more than that, treat it as a contract change.
3. Follow "Verify & Stop" and "Close the Block" in `agents/builder.md`, logging it as `Fix: [name]`.

## Feature or Contract Change — `SPEC.md` must change
1. Do not write code yet. Propose only the delta: sections that change, new or modified blocks, and any completed block it affects. Do not rewrite the rest of the spec.
2. If it relies on an unverified API or library, make validating it the first new block.
3. **Stop** and wait for approval.
4. Once approved: update `SPEC.md` (and the affected `specs/` files), adjust `check.sh` only if the approved delta includes it, and record the change in Current State. New blocks continue the existing numbering.
5. **Stop.** Offer to commit the spec update so the next block is reviewed as a clean diff, and wait for the user to start the first new block with `agents/builder.md`.
