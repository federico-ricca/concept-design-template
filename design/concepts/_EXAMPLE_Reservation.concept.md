# Concept: `Reservation` [`User`, `Resource`]

> **Example only.** Shows the expected level of detail. Delete it or keep it
> for reference.

| Field | Value |
|---|---|
| Status | example |
| Familiar from | Restaurant booking, meeting-room booking, library holds |
| Realizes stories | US-02 (book a room), US-05 (cancel a booking) |
| Owner module | `src/concepts/reservation/` |

## Purpose
Let users claim exclusive use of a resource for a time window, so they can rely
on it being available when they arrive.

## Operational principle
> after `offer(r, slot)` and `reserve(u, r, slot)`, user `u` holds the slot and
> any other `reserve(v, r, slot)` fails until `u` calls `cancel`; after that,
> `v` can reserve it.

## State
```
a set of Slots with
  a resource Resource
  a start DateTime
  an end DateTime
  an optional holder User
```

## Actions
```
offer (resource: Resource, start: DateTime, end: DateTime): (slot: Slot)
  requires start < end and no existing slot of resource overlaps [start, end)
  effects  create new slot with no holder; return it

reserve (user: User, slot: Slot): ()
  requires slot exists and has no holder
  effects  set holder of slot to user

reserve (user: User, slot: Slot): (error: String)
  requires slot has a holder
  effects  return error "slot unavailable"

cancel (user: User, slot: Slot): ()
  requires holder of slot is user
  effects  clear holder of slot

withdraw (slot: Slot): ()
  requires slot has no holder
  effects  delete slot
```

## Queries
```
_availableSlots (resource: Resource): (slot: Slot)
_reservationsOf (user: User): (slot: Slot)
```

## Invariants
- No two slots of the same resource overlap.
- A slot has at most one holder.

## Design notes
- **Alternatives considered:** waitlists. Rejected here and left to a separate
  `Queueing` concept if ever needed, to avoid overloading.
- **Why not merge with Notification:** reminders have a different purpose;
  they are composed via syncs.
- **Known variants:** capacity > 1 (group bookings) would make `holder` a set.
