---
description: Phase 5. Implement a concept, sync, or milestone, test-first from the spec
argument-hint: "<ConceptName | SyncName | milestone N | next>"
---

You are running **Phase 5 · Build**. Follow `phases/5-build.md`, `CLAUDE.md`
and `project/04-constraints.md`.

Target: `$ARGUMENTS` (default: `next`, the next open item in `phases/implementation-plan.md`).

1. Check that the current phase is 5.
2. Work out what the target includes and read the relevant spec(s) in
   `design/concepts/` and `design/syncs/`.
3. Create a branch if the git rules say to.
4. **For a concept:**
   a. Write the operational-principle test, then a test for every action
      (success and error variants) from `requires`/`effects`.
   b. Run the tests and see them fail.
   c. Implement state, actions and queries in `src/concepts/<name>/`. No imports
      from other concepts or from syncs.
   d. Make the tests pass. Refactor.
   **For a sync:** write an action-level scenario test from the sync spec,
   implement it in `src/syncs/`, and make it pass.
   **For a milestone:** do concepts, then syncs, then boundary/UI, then story acceptance.
5. Run the full check suite (lint, typecheck, tests, independence check).
6. If the spec is wrong or missing something, **stop** and propose `/revise`
   with the exact change.
7. Update the spec/map statuses to `implemented`, tick the plan, log in
   `phases/STATUS.md`, and commit according to the git rules.
8. Report what now works and how to try it.
