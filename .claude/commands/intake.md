---
description: Phase 0. Review the intake files, find gaps, and interview the user until the brief is complete
---

You are running **Phase 0 · Intake**. Follow `phases/0-intake.md` and `CLAUDE.md`.

1. Confirm in `phases/STATUS.md` that the current phase is 0. If it isn't, say
   so and suggest `/revise` or `/status` instead of continuing.
2. Read `project/01-system-description.md`, `02-platform.md`,
   `03-user-stories.md` and `04-constraints.md`.
3. Produce a short **gap report** grouped by file: missing, vague, contradictory,
   or risky items. Also flag mismatches between the platform choice and the
   constraints or scale.
4. Ask the user the most important questions, **at most 5 at a time**, with
   suggested answers where you can.
5. Write the user's answers back into the right files. Mark any assumption you
   make as `ASSUMPTION:`.
6. Update the checklist in `phases/STATUS.md`. When every exit criterion is
   met, set `phase_state: ready-for-gate` and tell the user to run `/gate`.

Additional focus from the user (may be empty): $ARGUMENTS
