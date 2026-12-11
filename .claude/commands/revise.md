---
description: Make a design change safely. Analyze its impact, update artifacts, and re-open the earliest affected phase
argument-hint: "<description of the change, e.g. 'add US-12: users can share lists'>"
---

The user wants to change something: **$ARGUMENTS**

1. Read `phases/STATUS.md` to learn the current phase.
2. Classify the change and find the **earliest affected phase**:
   - New/changed story, platform or constraint → phase 0
   - New, split, merged or removed concept, or a changed purpose → phase 1
   - Changed state/actions/principle of a concept → phase 2
   - Changed composition, sync or architecture/tech choice → phase 3
   - Changed plan/milestones → phase 4
3. Produce an **impact analysis**: affected intake items, concepts, syncs,
   ADRs, plan milestones, code modules and tests.
4. Propose the exact edits and ask the user to approve.
5. After approval:
   - Apply the design edits (record an ADR if the decision is significant).
   - Add a row to *Revisions* in `phases/STATUS.md`.
   - If the earliest affected phase is before the current phase, set
     `current_phase` back to it with `phase_state: in-progress`. Later phases
     must pass their gates again, but only for the affected items. Note the
     scope in the Revisions row.
   - Otherwise, add the work to the current phase's checklist.
6. Say which command to run next.

Never change code before the corresponding design artifacts are updated.
