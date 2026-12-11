# 02 · Platform

> **Choose one primary platform** and fill in only its section. Delete the
> other section. If you are unsure, leave it as `undecided` and list your
> considerations; `/intake` will help you decide.

## Primary platform

```
platform: web        # web | desktop | undecided
```

## Why this platform?
<!-- Reasons, constraints, user expectations -->

---

## A · Web

| Question | Answer |
|---|---|
| Rendering style | SPA / SSR / static + API / server-rendered with progressive enhancement |
| Frontend framework (if any) |  |
| Backend runtime/framework |  |
| API style | REST / GraphQL / RPC / server actions |
| Persistence | Postgres / SQLite / MongoDB / … |
| Auth | Email+password / OAuth / SSO / magic link / none |
| Hosting target | Vercel / Fly / AWS / on-prem / … |
| Browsers to support |  |
| Mobile responsive? | yes / no |
| PWA / offline? | yes / no |
| Accessibility target | e.g. WCAG 2.2 AA |
| i18n / l10n |  |

**How this maps to concept design:** each incoming HTTP request is modeled as an
action of a boundary pseudo-concept (e.g. `Requesting.request`). Syncs turn
requests into concept actions and concept results into responses.

---

## B · Desktop

| Question | Answer |
|---|---|
| Target OSes | Windows / macOS / Linux |
| Shell / toolkit | Tauri / Electron / .NET (WPF/MAUI/Avalonia) / Qt / native / … |
| UI language/framework |  |
| Local persistence | SQLite / files / embedded KV / … |
| Sync with a server? | none / optional / required |
| Offline-first? | yes / no |
| Installer / distribution | MSI / DMG / AppImage / app store / auto-update |
| Code signing |  |
| OS integration | tray, notifications, file associations, shortcuts, … |
| Accessibility target |  |

**How this maps to concept design:** UI events (button clicks, menu commands,
IPC messages) are modeled as actions of a boundary pseudo-concept (e.g.
`UserInterface.command`). Syncs map them onto concept actions.

---

## Secondary platforms (later)
<!-- e.g. "mobile companion app in v2" -->

---
_Intake status:_ ☐ draft ☐ reviewed by Claude ☐ approved
