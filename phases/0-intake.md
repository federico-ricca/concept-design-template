# Phase 0 · Intake

**Command:** `/intake`

## Goal
Get a complete, consistent, unambiguous statement of *what* to build, *for
whom*, *on which platform*, and *under which rules*, before any design starts.

## Inputs
- `project/01-system-description.md`
- `project/02-platform.md`
- `project/03-user-stories.md`
- `project/04-constraints.md`

## Allowed work
- Reading and critiquing the intake files
- Asking the user clarifying questions (batched, at most about 5 at a time)
- Editing intake files with the user's answers, and marking assumptions
- Suggesting missing stories, non-goals or constraints (as suggestions, not facts)

## Not allowed
- Defining concepts formally (phase 1)
- Choosing libraries or writing code

## Steps
1. Read all four files. Note empty sections, contradictions and vague terms.
2. Check that the platform choice is consistent with constraints and scale.
3. Check that stories have IDs, roles and priorities. Propose splits for stories that are too large.
4. Ask the user questions, then write the answers back into the files.
5. Fill `phases/STATUS.md` with the checklist and mark `ready-for-gate` when done.

## Outputs
- Completed intake files, each marked *reviewed by Claude*
- A list of explicit assumptions in each file's *Open questions* section

## Exit criteria
- [ ] System description: problem, users, goals and non-goals are filled in
- [ ] Platform: `web` or `desktop` chosen, with the key sub-options answered or marked TBD-for-phase-3
- [ ] At least the Must-have stories have IDs, a role and a benefit
- [ ] Constraints: language(s), git rules, CI provider and testing approach are stated or delegated
- [ ] No blocking open questions remain
- [ ] **User explicitly approves**
