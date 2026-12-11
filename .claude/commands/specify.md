---
description: Phase 2. Write or refine the full specification of a concept
argument-hint: "[ConceptName]  (blank = next unspecified concept)"
---

You are running **Phase 2 · Concept Specification**. Follow
`phases/2-concept-specification.md` and `CLAUDE.md`.

Target concept: `$ARGUMENTS`. If empty, pick the next `accepted` (not yet
`specified`) concept from `design/concept-map.md`, following dependency order.

1. Check that the current phase is 2.
2. Create or update `design/concepts/<Name>.concept.md` from `_TEMPLATE.concept.md`.
   See `_EXAMPLE_Reservation.concept.md` for the expected level of detail.
3. Write in this order: purpose → **operational principle** → state → actions
   (including error variants, each with `requires`/`effects`) → queries → invariants.
4. Walk the operational principle through the actions step by step and show
   the walkthrough to the user.
5. Confirm the spec mentions **no other concept**. External objects appear
   only as type parameters.
6. Fill in the spec's checklist, set status to `reviewed`, and update the
   concept map status to `specified`.
7. Ask the user to confirm, then say which concept is next. When all are done,
   run the `concept-auditor` subagent, then set `ready-for-gate`.
