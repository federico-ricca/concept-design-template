# Concept: `<ConceptName>` [`<TypeParam1>`, `<TypeParam2>`]

> Copy to `design/concepts/<ConceptName>.concept.md`. Type parameters are the
> outside objects this concept handles **only as opaque identifiers** (e.g.
> `User`, `Item`). The concept knows nothing else about them.

| Field | Value |
|---|---|
| Status | draft / reviewed / approved / implemented |
| Familiar from | <!-- e.g. "Reddit upvotes", "library holds" --> |
| Realizes stories | <!-- US-01, US-04 --> |
| Owner module | `src/concepts/<concept-name>/` |

## Purpose
<!-- ONE sentence. What is this concept FOR? The value it gives users, not how it works.
     Good: "rank items by community approval". Bad: "store votes in a table". -->

## Operational principle
<!-- The archetypal scenario that shows the purpose being fulfilled, written as
     "after <actions>, <observable outcome>". This becomes the primary test. -->

> after `actionA(x, …)` and then `actionB(…)`, `<observable result>`

## State
<!-- Sets and relations, declared abstractly. No implementation types. -->

```
a set of <Things> with
  a <field> <Type>
  an optional <field> <Type>
  a set of <field> <Type>
```

## Actions
<!-- Every action has a precondition (requires) and an effect (effects).
     Actions take and return only primitive values and type-parameter IDs. -->

```
actionName (arg1: Type, arg2: Type): (result: Type)
  requires <precondition on state and args>
  effects  <how state changes; what is returned>

actionName (arg1: Type): (error: String)
  requires <the failure case>
  effects  <return error; no state change>
```

## Queries
<!-- Read-only accessors the UI/syncs need. Prefix with underscore. -->

```
_getX (arg: Type): (x: Type)
```

## Invariants
- 

## Design notes
- **Alternatives considered:** 
- **Why not merge with / split from …:** 
- **Known variants (generic reuse):** 

## Checklist (for `/gate` and the auditor)
- [ ] Purpose is a single, compelling, user-facing need
- [ ] Operational principle demonstrates the purpose
- [ ] No reference to any other concept's state or actions
- [ ] Type parameters used for all external objects
- [ ] Every action has `requires` and `effects`
- [ ] State is sufficient for all actions and queries, and nothing more
- [ ] Name describes behavior, not the app domain
