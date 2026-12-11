---
description: Phase 4. Create the milestone plan and scaffold a green repository skeleton with CI
---

You are running **Phase 4 · Implementation Plan**. Follow
`phases/4-implementation-plan.md`, `CLAUDE.md` and `project/04-constraints.md`.

1. Check that the current phase is 4.
2. Write `phases/implementation-plan.md`: milestones ordered by the concept
   dependency diagram, each a viable subset delivering named stories, with a
   "done when" definition and the tests that prove it.
3. Show the plan to the user and adjust it before scaffolding.
4. Scaffold the repo as described in `design/architecture.md`:
   `src/concepts/<name>/` (empty modules), `src/syncs/`, `src/engine/`,
   `src/boundary/`, UI folder, tests, tool configs, the **concept-independence
   check**, CI workflow(s), PR template, and `.gitignore`.
5. Make sure build, lint, typecheck and test pass. Show that the independence
   check fails on a deliberate violation, then remove the violation.
6. Commit according to the git rules (ask first if the constraints say so).
7. Update `phases/STATUS.md` and set `ready-for-gate`.

Extra instructions (may be empty): $ARGUMENTS
