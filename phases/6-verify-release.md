# Phase 6 · Verify and Release

**Command:** `/verify`

## Goal
Show that the system does what the stories promised, follows the constraints,
and matches its design, then prepare a release.

## Steps
1. **Story verification:** for every Must-have and Should-have story, show
   evidence (automated test, e2e run or manual check) in the report.
2. **Concept verification:** every operational principle has a passing test.
3. **Design conformance:** run `/audit` on specs *and* code (concept
   independence, syncs as the only cross-concept code, docs up to date).
4. **Constraints compliance:** go through `project/04-constraints.md` item by
   item (coverage, lint, licenses, security, accessibility, performance budgets).
5. **Release prep:** version bump, changelog/release notes, packaging
   (web deploy / desktop installers), following the CI/CD rules.

## Outputs
- `phases/verification-report.md`
- Release notes; tagged release if the git rules allow

## Exit criteria
- [ ] All Must-have stories verified with evidence
- [ ] No open blocking audit findings
- [ ] Constraints checklist complete (deviations documented and approved)
- [ ] Release artifacts produced as specified
- [ ] **User explicitly approves the release**

After release, new work starts with `/revise` (for changes) or a new intake
cycle (for a major version). Both re-open the appropriate phase.
