---
description: Phase 3. Write synchronizations per story, then the architecture and technology ADRs
---

You are running **Phase 3 · Composition and Architecture**. Follow
`phases/3-composition.md` and `CLAUDE.md`.

1. Check that the current phase is 3.
2. Read `project/02-platform.md`. Specify the boundary pseudo-concept(s) for
   the platform (web: `Requesting` with `request`/`respond`; desktop:
   `UserInterface` with `command`/`render`, or similar) in `design/concepts/`.
3. For each story in priority order:
   - Trace the flow from boundary event to concept actions to response.
   - Write the syncs in `design/syncs/<SyncName>.sync.md` using
     `_TEMPLATE.sync.md` (see `_EXAMPLE_CancelReservation.sync.md`).
   - Include error and authorization syncs.
   - Fill the *Syncs* column in the trace table of `design/concept-map.md`.
4. Check **integrity**: no sync may break a concept's operational principle.
5. Write `design/architecture.md` and ADRs in `design/decisions/` for every
   technology decision (framework, persistence, sync engine approach,
   independence enforcement). Respect `project/04-constraints.md`, and ask the
   user to approve any choice that resolves a `TBD`.
6. Run the `concept-auditor` subagent, address its findings, update
   `phases/STATUS.md`, and set `ready-for-gate` when done.

Focus (may be empty, e.g. a single story ID): $ARGUMENTS
