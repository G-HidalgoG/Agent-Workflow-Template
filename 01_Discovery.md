# 01 — Discovery

Read `Rules.md`. Do **not** write app code, install dependencies, or run spikes during Discovery—validate unverified APIs or libraries in **Block 1** instead. Goal: approved `SPEC.md`, `check.sh`, `.gitignore` edits (if needed), and initial `RUNLOG.md`.

## Entry Modes
- **Greenfield:** Start from the user's description.
- **Existing notes (e.g., Obsidian folder in `planning/` or `docs/`):** List filenames first and ask before reading if there are more than ~8 files. Ignore `.obsidian/` and unrelated files; do not follow `[[wikilinks]]` outside it. Skip `.env`/key files, and stop if you hit sensitive data inside a note. Treat notes as read-only unless asked to edit.

If the user is unsure, propose the simplest default plus one alternative (1-line trade-off).

## Round 1 — Alignment & Audit
Send one short message, then **stop and wait**. Resolve contradictions before Round 2.
- **Greenfield:** Ask only what is missing: v1 goal & done criteria, out of scope, stack, and unfamiliar areas.
- **Existing notes:** Summarize what is decided, missing v1 boundaries/done criteria, and only real flaws (contradictions, circular logic, rule conflicts)—each with **one concrete fix** to debate. If nothing is broken, say so (no nitpicks).

## Round 2 — Contract & Checks
Send one short message with **proposals** (ask only for corrections or vetos), then **stop and wait**:
1. **Modules & I/O split:** Propose simple inputs/outputs, logic vs. I/O modules, and a thin entry point. Keep a single `SPEC.md` unless it would exceed ~200 lines or cover 3+ independent areas; then propose an index plus one `specs/` file per area.
2. **Dependencies vs. adapters:** Separate proposed core libraries from external APIs/SDKs to isolate.
3. **Privacy & `.gitignore`:** Confirm `.env`, sensitive data, and whether `.obsidian/` or private notes stay ignored.
4. **`check.sh` & Block 1:** Propose minimal stack checks (syntax/lint, type check if useful, tests) and flag any unverified integration for Block 1.

## Approval & Setup
1. Draft `SPEC.md` (plus any agreed `specs/` files, following `templates/SPEC.md`), `check.sh`, and any `.gitignore` edits in one message. Wait for approval.
2. Once approved: save those files and initialize `RUNLOG.md` (from `templates/RUNLOG.md`), run `chmod +x check.sh && bash -n check.sh`, report missing local CLI tools, fill in Current State, and log the initial entry in `RUNLOG.md`.
3. **Stop.** Offer to commit this setup so Block 1 is reviewed as a clean diff, and wait for the user to start Block 1 with `agents/builder.md`.
