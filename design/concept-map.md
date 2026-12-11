# Concept Map

> Produced in **phase 1** (`/discover`) and maintained in later phases.
> Source of truth for *which* concepts exist and *why*.

## 1. Concept inventory

| Concept | Type params | Purpose (one line) | Familiar from | Status | Spec |
|---|---|---|---|---|---|
| <!-- Session --> | <!-- [User] --> |  |  | candidate | <!-- link --> |

Status values: `candidate` → `accepted` → `specified` → `implemented`, or
`rejected` (keep the row, with a reason under *Decisions*).

## 2. Boundary pseudo-concepts

| Name | Platform | Represents |
|---|---|---|
| <!-- Requesting --> | <!-- web --> | <!-- incoming HTTP requests and responses --> |

## 3. Story → concept/sync trace

| Story | Concepts | Syncs (phase 3) | Covered? |
|---|---|---|---|
| US-01 |  |  | ☐ |

## 4. Concept dependency diagram

> Jackson's dependency diagram: an arrow from A to B means "A only makes sense
> in an app that also has B" (a design dependency, **not** a code import).
> It defines viable subsets and a sensible build order.

```mermaid
graph TD
  %% Example:
  %% Reservation --> Session
  %% Notification --> Reservation
```

## 5. Viable subsets / MVP cut
<!-- Smallest set of concepts that delivers coherent value; order of increments. -->

## 6. Design checks
- [ ] Every concept has exactly one purpose (no overloading)
- [ ] No two concepts share a purpose (no redundancy)
- [ ] Familiar concepts reused where possible
- [ ] Every Must-have story is covered
- [ ] Concepts that seem to need each other's internals are flagged for review

## 7. Decisions and rejected candidates
- 
