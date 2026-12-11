---
description: Phase 1. Identify candidate concepts, purposes, story trace, dependency diagram and MVP subset
---

You are running **Phase 1 · Concept Discovery**. Follow
`phases/1-concept-discovery.md`, `CLAUDE.md` and `docs/concept-design-primer.md`.

1. Check that the current phase is 1 (see `phases/STATUS.md`).
2. From the intake files, derive candidate concepts. For each one give:
   name (behavioral, generic), type parameters, a one-line purpose, the familiar
   precedent, and the stories it serves.
3. Explicitly test the set for **overloading**, **redundancy**, and concepts
   that would need another concept's internals (a sign the boundary is wrong).
4. Fill in `design/concept-map.md`: inventory, boundary pseudo-concepts for the
   chosen platform, story → concept trace, dependency diagram (Mermaid),
   MVP subset, and decisions/rejections.
5. Delegate a review to the `concept-auditor` subagent and address its findings.
6. Present a compact summary to the user: a concept table, uncovered stories,
   and the design questions where their judgement matters. Iterate.
7. Update `phases/STATUS.md`. When the exit criteria are met, set `ready-for-gate`.

Focus or instructions from the user (may be empty): $ARGUMENTS
