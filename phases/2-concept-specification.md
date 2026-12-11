# Phase 2 · Concept Specification

**Command:** `/specify [ConceptName]`. With no argument, it works on the next unspecified concept.

## Goal
Write a precise, independent specification for every accepted concept:
purpose, operational principle, state, actions (requires/effects), queries
and invariants.

## Inputs
- `design/concept-map.md` (accepted concepts)
- `design/concepts/_TEMPLATE.concept.md`

## Allowed work
- Creating and refining `design/concepts/<Name>.concept.md`
- Adjusting the concept map if specification shows a split/merge is needed.
  Record it in *Decisions*. If a story trace changes, tell the user.

## Not allowed
- Referring to another concept's state/actions inside a spec
- Syncs, architecture or code

## Steps (per concept)
1. Copy the template. Restate the purpose and type parameters from the map.
2. Write the **operational principle** first: the scenario that shows why the concept exists.
3. Define the minimum **state** needed to support the principle.
4. Define **actions**, including error/failure variants, each with `requires` and `effects`.
5. Add the **queries** the UI and syncs will need.
6. Walk the principle through the actions to check the spec is consistent.
7. Complete the checklist at the bottom of the spec and set status to `reviewed`.
8. When all concepts are specified, run `/audit`.

## Outputs
- One spec file per accepted concept

## Exit criteria
- [ ] Every accepted concept has a spec with status `reviewed` or better
- [ ] Every operational principle can be traced through the defined actions
- [ ] No spec references another concept (auditor-verified)
- [ ] Concept map statuses updated to `specified`
- [ ] **User explicitly approves**
