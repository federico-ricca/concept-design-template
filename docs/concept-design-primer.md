# Concept Design: A Working Primer

A short reference for this project, written in our own words. Sources:
Daniel Jackson, *The Essence of Software* (Princeton University Press, 2021),
the site essenceofsoftware.com, and Eagon Meng and Daniel Jackson, *What You
See Is What It Does: A Structural Pattern for Legible Software* (2025), which
introduces synchronizations.

---

## 1. The core idea

Software should be designed as a collection of **concepts**: small, self-contained
units of functionality, each with one clear purpose that users can
understand. Examples are a trash can, an upvote, a shopping cart, a session or
a label. Users learn an app *through* its concepts, so clean concepts make
software easier to use and to build.

## 2. Anatomy of a concept

| Part | Meaning |
|---|---|
| **Name [type params]** | Behavioral, generic name. Type parameters stand for outside objects, which the concept treats as opaque IDs. |
| **Purpose** | Why the concept exists: the user value. One purpose only. |
| **Operational principle** | A typical scenario that shows how the purpose is fulfilled ("after X and Y, Z holds"). It works as both an explanation and a test. |
| **State** | What the concept remembers, as abstract sets and relations. |
| **Actions** | How the state changes, each with a precondition (*requires*) and an outcome (*effects*). Some come from users, some from the system. |
| **Queries** | Read-only views of the state. |

## 3. Design principles

- **Independence.** A concept can be understood, specified, implemented and
  tested without reference to any other concept. This is what makes concepts
  reusable and the system legible.
- **Genericity / polymorphism.** Concepts are parameterized over the types they
  handle (`Labeling [Item]`, not `TaskTags`), which makes reuse across apps natural.
- **Familiarity.** Prefer concepts users already know from other software.
  A familiar concept needs no new mental model.
- **Specificity.** One purpose per concept, one concept per purpose. Its two
  failure modes:
  - *Overloading*: a single concept is made to serve several purposes, so they
    interfere with each other.
  - *Redundancy*: several concepts serve one purpose, which confuses users and
    duplicates code.
- **Integrity.** When concepts are composed, the composition must not break any
  concept's own behavior (its operational principle and invariants still hold).

## 4. Composition through synchronizations

Concepts never call each other. The application wires them together with
**synchronizations (syncs)**, declarative rules of the form:

```
sync <Name>
when   <Concept>.<action>(…) has occurred        (possibly several, in one flow)
where  <state of some concepts satisfies …>      (read-only)
then   <Concept>.<action>(…)                     (one or more)
```

- The outside world enters through **boundary pseudo-concepts**. For a web
  app, a `Requesting` concept whose `request` action fires on each HTTP request
  and whose `respond` action sends the reply. For a desktop app, a `UserInterface`
  concept for commands/events.
- Authentication, authorization, notifications and cascading deletes are all
  syncs between otherwise unrelated concepts.
- Because all cross-concept behavior lives in syncs, reading the syncs for a
  feature tells you exactly what that feature does.

## 5. Concept dependency diagram

An arrow **A → B** means "A only makes sense in an app that also has B" (e.g.
`Commenting` on posts needs `Posting`). This is a *design* dependency, not a
code dependency. The diagram shows:
- which **subsets** of concepts make a coherent product (MVP, increments), and
- a sensible **build order**.

## 6. From concepts to code (as used in this template)

| Design | Code |
|---|---|
| Concept | One module (`src/concepts/<name>/`) with its own state store; no imports from other concepts |
| Type parameter | An opaque ID type (string/UUID) |
| Action | A public function/method; returns a result *or* an error value |
| Query | A read-only function prefixed `_` (or in a `queries` submodule) |
| Operational principle | The first, most important test of the module |
| Sync | A rule/handler in `src/syncs/` run by a small engine or orchestration layer |
| Boundary pseudo-concept | HTTP routes / IPC handlers that turn I/O into actions |

## 7. Smells to watch for

- A concept's purpose names a mechanism ("store", "manage", "handle").
- A spec mentions another concept by name.
- A concept has an action that exists only to serve another concept.
- Two concepts with near-identical state.
- A user story that no concept "owns".
- Business logic in a route/controller/UI component instead of a sync.

## 8. Specification notation (used in this repo)

```
concept Upvote [Item, User]
purpose  rank items by how many users approve of them
principle after upvote(i, u), the count for i goes up by one;
          a second upvote(i, u) by the same user has no effect,
          and after unvote(i, u) the count goes back down
state
  a set of Votes with
    an item Item
    a user User
actions
  upvote (item: Item, user: User)
    requires no vote by user for item
    effects  add vote (item, user)
  unvote (item: Item, user: User)
    requires a vote by user for item exists
    effects  remove that vote
queries
  _count (item: Item): (n: Number)
```
