# Phase 3 · Composition and Architecture

**Command:** `/compose`

## Goal
Compose the concepts into an application with **synchronizations**, and decide
how the design maps onto the chosen platform and technology.

## Inputs
- Concept specs, concept map
- `project/02-platform.md`, `project/04-constraints.md`

## Allowed work
- Writing sync specs in `design/syncs/`
- Specifying boundary pseudo-concepts (`Requesting` for web, `UserInterface` for desktop) in `design/concepts/`
- Writing `design/architecture.md` and ADRs for technology choices
- Resolving remaining `TBD` items in platform/constraints, with the user's approval

## Not allowed
- Production code. Small throwaway spikes are allowed if recorded in an ADR and deleted afterwards.

## Steps
1. For each story, trace the flow: boundary event → concept actions → state
   reads → response/UI update. Write one or more syncs for it.
2. Add syncs for errors and authorization (what happens when a precondition fails).
3. Check **integrity**: no sync should break another concept's operational
   principle (e.g. by changing its state behind its back).
4. Fill in the trace table *Syncs* column in `design/concept-map.md`.
5. Write `design/architecture.md`: layers, sync execution model, persistence,
   how independence is enforced, platform specifics.
6. Record significant technology choices as ADRs.
7. Run `/audit`.

## Outputs
- `design/syncs/*.sync.md`
- `design/architecture.md`
- `design/decisions/NNNN-*.md`

## Exit criteria
- [ ] Every Must-have story is traceable to concrete syncs
- [ ] Failure/authorization paths are covered by syncs
- [ ] Architecture defines how concept independence is enforced in code
- [ ] All tech choices needed for phase 4 are decided (ADRs)
- [ ] Auditor reports no unresolved blocking findings
- [ ] **User explicitly approves**
