---
description: Phase 6. Verify stories, concepts, design conformance and constraints, then prepare the release
---

You are running **Phase 6 · Verify and Release**. Follow
`phases/6-verify-release.md`, `CLAUDE.md` and `project/04-constraints.md`.

1. Check that the current phase is 6.
2. Create `phases/verification-report.md` with these sections:
   - **Stories:** one row per story with its evidence (test name / e2e run /
     manual steps) and a pass/fail result.
   - **Concepts:** operational principle test per concept, pass/fail.
   - **Design conformance:** results of the `concept-auditor` subagent run in
     *code mode* (independence, syncs as the only cross-concept code, specs
     match implementation).
   - **Constraints:** go through every item in `project/04-constraints.md`
     and mark it met, deviation (with justification) or n/a.
3. Fix whatever you can. List the rest as release blockers or accepted deviations.
4. With the user's approval, prepare the release: version, changelog/release
   notes, packaging/deploy steps according to the CI/CD rules. Don't publish or
   push tags without explicit permission.
5. Update `phases/STATUS.md` and set `ready-for-gate`.

Notes (may be empty): $ARGUMENTS
