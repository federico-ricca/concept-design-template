---
description: Check the current phase's exit criteria and, with explicit user approval, advance to the next phase
---

Run the **phase gate** for the current phase.

1. Read `phases/STATUS.md` and the current phase file.
2. Check **each exit criterion against the actual files** (don't trust ticks).
   For phases 1–3 and 6, delegate a review to the `concept-auditor` subagent
   and include its blocking findings.
3. Present a gate report:

   | Criterion | Status | Evidence / gap |
   |---|---|---|

   followed by an overall verdict: **PASS** or **NOT READY** (with what's missing).
4. If NOT READY: update the checklist in `STATUS.md`, keep the phase open, and
   suggest the next command.
5. If PASS: ask the user to **explicitly approve** the transition. Don't
   advance without a clear "yes".
6. After approval:
   - Add a row to the *Gate log* (date, phase, PASS, notes).
   - Set `current_phase` to N+1, `phase_name`, `phase_state: in-progress`, and `last_updated`.
   - Update the *Phase overview* table.
   - Replace *Current phase checklist* with the exit criteria of the new phase.
   - Move any parked items for the new phase into its checklist or notes.
   - Commit the design docs if the git rules allow (e.g. `docs: pass gate N`).
   - Tell the user which command starts the new phase.

User comments (may be empty): $ARGUMENTS
