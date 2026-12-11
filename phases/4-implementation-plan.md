# Phase 4 · Implementation Plan

**Command:** `/plan`

## Goal
Turn the design into an ordered, incremental build plan, and set up the
repository, tooling and CI as `project/04-constraints.md` requires.

## Inputs
- Concept map (dependency diagram, MVP subset), specs, syncs, architecture, ADRs
- `project/04-constraints.md`

## Allowed work
- Writing `phases/implementation-plan.md`
- Scaffolding: directory structure, package manifests, formatter/linter/type
  checker config, test runner, architecture/independence check, CI workflow,
  PR template, `.gitignore`, README updates
- An empty "walking skeleton" that builds and passes CI

## Not allowed
- Implementing concept behavior (phase 5)

## Steps
1. Order the work along the dependency diagram. Concepts with no dependencies
   come first. Each increment should be a **viable subset** that delivers stories.
2. For each milestone, list: concepts, syncs, UI pieces, stories delivered, and
   the tests that prove it.
3. Scaffold the repo according to `design/architecture.md` and the constraints.
4. Set up CI with the required checks, including the concept-independence check.
5. Commit the skeleton following the git rules.

## Outputs
- `phases/implementation-plan.md`
- A building, green repository skeleton

## Exit criteria
- [ ] Plan covers all Must-have stories in ordered milestones
- [ ] Each milestone states its "done" definition and tests
- [ ] Skeleton builds; lint, typecheck and test pass locally and in CI
- [ ] Concept-independence check is in place (and fails on a deliberate violation)
- [ ] **User explicitly approves**
