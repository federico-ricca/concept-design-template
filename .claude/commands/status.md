---
description: Show the current phase, progress against its exit criteria, and the next step
---

Read `phases/STATUS.md` and the phase file for the current phase
(`phases/<N>-*.md`). Then report briefly:

1. **Current phase** and its state (in-progress / ready-for-gate / blocked).
2. **Exit criteria:** which are done and which are open. Verify against the
   actual files rather than trusting stale ticks, and fix `STATUS.md` if it is out of date.
3. **Blockers and open questions**, if any.
4. **Parked items** that belong to the *next* phase.
5. **Recommended next action**: the exact command to run (e.g. `/specify Session`, `/gate`).

Keep it short. Don't start doing the work.
