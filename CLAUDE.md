# CLAUDE.md: Standing instructions

This project is built with **Concept Design** (Daniel Jackson) and a **phased,
gated workflow**. Read this file at the start of every session.

## 1. Orient first

At the start of every session, or before any non-trivial task:

1. Read `phases/STATUS.md` to learn the **current phase**.
2. Read the matching phase file `phases/<N>-*.md` (goal, allowed work, exit criteria).
3. Read `project/04-constraints.md`. Those constraints are **binding**.
4. If you are unsure about the method, read `docs/concept-design-primer.md`.

## 2. Phase discipline

- Do only the work that belongs to the current phase. If the user asks for
  something from a later phase, say which phase it belongs to and offer either
  (a) to finish the current gate first, or (b) to record it as a note in
  `phases/STATUS.md` under *Parked items*.
- **Never advance the phase on your own.** Only `/gate` advances a phase, and
  only after the user explicitly approves.
- Design changes after a phase has closed go through `/revise`. That command
  records the change and re-opens the earliest affected phase.
- Keep `phases/STATUS.md` up to date: tick checklist items as you go and add a
  line to the *Activity log* at the end of each work session.

## 3. Concept Design rules (all phases)

These rules are what this project is about. Treat a violation as a bug.

1. **A concept is a self-contained unit of user-facing functionality** with
   exactly one **purpose**. It has a name, purpose, type parameters, state,
   actions and an **operational principle**.
2. **Concepts are independent.** A concept never refers to another concept's
   state or actions, and never calls another concept. Objects from outside are
   **opaque identifiers** given as type parameters (e.g. `Reservation [User, Resource]`).
3. **Concepts are generic and reusable.** Prefer familiar concepts (Session,
   Upvote, Label, Reservation, Notification, …) over inventing new ones. Name
   concepts after the *behavior*, not the app's domain nouns (`Labeling`, not
   `ProjectTags`).
4. **One concept per purpose, one purpose per concept.** Watch for
   *overloading* (one concept serving two purposes) and *redundancy* (two
   concepts serving one purpose).
5. **Composition happens only through synchronizations (syncs):**
   `when` actions happen → `where` state holds → `then` invoke actions.
   Application glue lives in syncs, never inside concepts.
6. **Every user story must be traceable** to the concepts and syncs that
   realize it (see `design/concept-map.md`).
7. **The operational principle is the primary test.** Each concept's
   principle becomes an executable test in phase 5.

## 4. Code rules (phase 5 onwards)

- One module/package per concept (e.g. `src/concepts/<concept>/`). A concept
  module **must not import** any other concept module. Enforce this with a lint
  rule or an architecture test where the stack allows it.
- Each concept module owns its own state/persistence (its own tables,
  collection or store namespace). No cross-concept joins inside concepts.
- Syncs live in `src/syncs/` and are the **only** code that can reference more
  than one concept.
- UI/transport (HTTP routes, IPC handlers, views) lives outside concepts and
  talks to the system by triggering actions and reading concept queries.
- Write tests first from the concept spec: the operational principle, then
  each action's `requires`/`effects`.
- Follow `project/04-constraints.md` for language, style, git, CI/CD, and
  dependency policy. If a constraint conflicts with these rules, stop and ask.

## 5. Files and conventions

| Artifact | Location | Template |
|---|---|---|
| Concept spec | `design/concepts/<ConceptName>.concept.md` | `_TEMPLATE.concept.md` |
| Sync spec | `design/syncs/<SyncName>.sync.md` | `_TEMPLATE.sync.md` |
| Decision record | `design/decisions/NNNN-title.md` | `_TEMPLATE.adr.md` |
| Concept inventory and trace | `design/concept-map.md` |  |
| Architecture | `design/architecture.md` |  |

- Don't edit files whose names start with `_`. Copy them instead.
- Use PascalCase for concept names (`Reservation`) and sync names
  (`CancelReservationRequest`), and camelCase for actions (`reserve`, `cancel`).

## 6. Working style

- If intake information is missing or ambiguous, **ask** instead of guessing,
  and record the answer in the relevant `project/*.md` file.
- Keep design documents in sync with code. If implementation reveals a design
  flaw, propose a `/revise` rather than quietly diverging.
- Git actions (commits, branches, pushes, PRs) follow the *Git* section of
  `project/04-constraints.md`. If it is silent, don't push and don't open PRs
  without asking.
