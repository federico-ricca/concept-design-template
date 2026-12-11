# Phase 5 · Build

**Command:** `/build [target]`, where target is a concept name, a sync name,
`milestone N`, or `next`.

## Goal
Implement the plan milestone by milestone, test-first, keeping code and design
in step.

## Inputs
- `phases/implementation-plan.md`
- Specs, syncs, architecture, constraints

## Order inside a milestone
1. **Concepts.** For each concept:
   1. Write the operational-principle test.
   2. Write action tests (each `requires` and `effects`, including error variants).
   3. Implement state + actions + queries until green. Don't import other concepts.
2. **Syncs.** For each sync, write a scenario test at action level, then implement.
3. **Boundary and UI.** Wire requests/UI events to the engine, and read via queries.
4. **Story acceptance.** Run or automate the story's acceptance criteria.

## Rules
- If the spec turns out wrong or incomplete, **stop** and propose `/revise`.
  Don't silently diverge from the spec.
- Commits, branches and PRs follow `project/04-constraints.md`.
- Update spec status to `implemented` and the concept map when done.
- After each milestone, update `phases/STATUS.md` and show the user a demo note
  (what now works and how to try it).

## Exit criteria (whole phase)
- [ ] All milestones in the plan are complete
- [ ] All concept principle tests, action tests and sync tests pass in CI
- [ ] Independence check passes
- [ ] Design docs match the code (statuses updated, no unrecorded divergence)
- [ ] **User explicitly approves**

> A single milestone can be "gated" informally. Phase 5's formal gate is at the end.
