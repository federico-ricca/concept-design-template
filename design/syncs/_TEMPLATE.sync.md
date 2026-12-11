# Sync: `<SyncName>`

> Copy to `design/syncs/<SyncName>.sync.md`. A sync is the **only** place
> where two or more concepts meet. Read it as:
> *when* these actions happen → *where* this state holds → *then* do these actions.

| Field | Value |
|---|---|
| Status | draft / reviewed / approved / implemented |
| Realizes stories | <!-- US-xx --> |
| Concepts involved | <!-- Requesting, Session, Reservation --> |
| Implemented in | `src/syncs/<sync-name>.*` |

## Rationale
<!-- Why this composition exists, in one or two sentences. -->

## Specification
```
sync <SyncName>
when
    <Concept>.<action> (<arg>: ?x, …): (<result>: ?y)
    <Concept>.<action> (…)               # all listed actions in the same flow
where
    in <Concept>: <query or state condition binding ?z>
then
    <Concept>.<action> (<arg>: ?x, <arg>: ?z)
```

- `?var` binds values across clauses.
- `when` matches completed actions (with their outputs) in the same causal flow.
- `where` only **reads** concept state (queries); it never changes it.
- `then` invokes actions; each may trigger further syncs.

## Edge cases and failure handling
<!-- What happens if a `then` action's precondition fails? Is an error response
     needed (e.g. a separate sync matching the error output)? -->

## Test scenario
<!-- Given / when / then at the action level. -->
