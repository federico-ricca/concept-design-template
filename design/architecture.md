# Architecture

> Produced in **phase 3** (`/compose`). Explains how concepts and syncs become
> running software on the chosen platform (`project/02-platform.md`).

## 1. Overview diagram

```mermaid
graph LR
  UI[UI / transport] -->|boundary actions| Engine[Sync engine]
  Engine --> C1[Concept A]
  Engine --> C2[Concept B]
  C1 --> S1[(A store)]
  C2 --> S2[(B store)]
```

## 2. Layers

| Layer | Location | May depend on | Must not depend on |
|---|---|---|---|
| Concepts | `src/concepts/<name>/` | language stdlib, own persistence | other concepts, syncs, UI |
| Syncs | `src/syncs/` | concept public APIs, sync engine | UI internals |
| Sync engine / runtime | `src/engine/` | — | specific concepts |
| Boundary (HTTP / IPC / UI events) | `src/boundary/` | engine | concept internals |
| UI | `src/ui/` or `web/` / `app/` | boundary | concepts directly (reads via queries only) |

## 3. Sync execution model
<!-- How syncs are run: in-process rule engine, explicit orchestration functions,
     event bus, … Transactions? Ordering? Error propagation? -->

## 4. Persistence
<!-- Per-concept storage strategy; IDs; migrations. -->

## 5. Platform specifics
<!-- Web: routing, auth, deployment. Desktop: shell, IPC, packaging, auto-update. -->

## 6. Enforcing concept independence
<!-- e.g. ESLint `no-restricted-imports`, dependency-cruiser, ArchUnit, import-linter,
     Cargo workspace boundaries, a custom test. -->

## 7. Related ADRs
- 
