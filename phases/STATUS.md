# Project Status

> Source of truth for where the project stands. Claude reads it at the start of
> each session and updates it as work progresses. Only `/gate` changes
> `current_phase`.

```yaml
current_phase: 0
phase_name: Intake
phase_state: in-progress   # in-progress | ready-for-gate | blocked
last_updated: YYYY-MM-DD
```

## Phase overview

| # | Phase | State | Gate passed |
|---|---|---|---|
| 0 | Intake | in-progress | — |
| 1 | Concept discovery | not started | — |
| 2 | Concept specification | not started | — |
| 3 | Composition and architecture | not started | — |
| 4 | Implementation plan | not started | — |
| 5 | Build | not started | — |
| 6 | Verify and release | not started | — |

## Current phase checklist
<!-- Copied from the phase file's exit criteria when the phase starts; ticked as work progresses. -->
- [ ] `project/01-system-description.md` complete
- [ ] `project/02-platform.md` decided (web or desktop)
- [ ] `project/03-user-stories.md` has prioritized stories and/or concepts
- [ ] `project/04-constraints.md` complete (no unresolved `TBD` that blocks design)
- [ ] All open questions answered or deferred explicitly
- [ ] User approved intake

## Blockers
- 

## Parked items
<!-- Ideas or requests that belong to a later phase. Format: [phase N] description -->
- 

## Revisions
<!-- Logged by /revise. Format: date · change · phases re-opened · status -->
| Date | Change | Re-opened from phase | Status |
|---|---|---|---|

## Gate log
| Date | Phase | Result | Notes |
|---|---|---|---|

## Activity log
<!-- One line per session: date · what was done · next step -->
- 
