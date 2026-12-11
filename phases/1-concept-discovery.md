# Phase 1 · Concept Discovery

**Command:** `/discover`

## Goal
Break the system into a set of **independent, purposeful, preferably familiar
concepts** that together cover the user stories.

## Inputs
- Approved intake files
- `docs/concept-design-primer.md`

## Allowed work
- Proposing candidate concepts with one-line purposes and type parameters
- Mapping stories to concepts
- Drawing the concept dependency diagram and identifying an MVP subset
- Naming boundary pseudo-concepts for the platform (e.g. `Requesting` for web)

## Not allowed
- Full state/action specs (phase 2), sync definitions (phase 3), code

## Steps
1. List the **nouns and verbs** in the description and stories. Group the verbs
   by the *purpose* they serve. Each coherent purpose is a candidate concept.
2. For every candidate, look for a **familiar concept** that already fits
   (Session, Authenticating, Labeling, Commenting, Upvote, Following,
   Reservation, Notification, Sharing, Trash, …) and prefer it.
3. Name concepts by behavior and make them **generic** (type parameters instead
   of domain types).
4. Check for **overloading** (one concept, several purposes) and
   **redundancy** (several concepts, one purpose). Split or merge as needed.
5. Fill the story → concept trace. Any uncovered story means a missing concept
   or a story that should be rethought.
6. Draw the dependency diagram and propose an MVP subset and increment order.
7. Run `/audit` and resolve its findings.
8. Present the inventory to the user for review.

## Outputs
- `design/concept-map.md` sections 1–7 filled in

## Exit criteria
- [ ] Every candidate is `accepted` or `rejected` (with a reason)
- [ ] Each accepted concept has exactly one stated purpose and its type parameters
- [ ] Every Must-have story maps to at least one concept
- [ ] Dependency diagram and MVP subset are defined
- [ ] Auditor reports no unresolved *blocking* findings
- [ ] **User explicitly approves**
