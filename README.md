# Concept Design Project Template for Claude Code

A drop-in project skeleton for building a new system with **Claude Code**, using
**Concept Design** (Daniel Jackson, *The Essence of Software*, and later work on
concepts + synchronizations).

You describe the system. Claude Code takes it through gated **phases**: intake,
concept discovery, concept specification, composition, planning, build and
verification. Nothing moves to the next phase until you approve it.

[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue.svg)](LICENSE)
[![Use this template](https://img.shields.io/badge/GitHub-Use%20this%20template-2ea44f?logo=github)](https://github.com/federico-ricca/concept-design-template/generate)

---

## Prerequisites

- [Claude Code](https://claude.com/claude-code), installed and signed in.
- Git, and optionally the [GitHub CLI](https://cli.github.com/) (`gh`).

## Quick start

1. Create a new repository from this template. Either:
   - click **Use this template** on GitHub, or
   - run `gh repo create my-app --template federico-ricca/concept-design-template --private --clone`, or
   - copy this folder into an empty repository.

   Then delete the files that are only about the template (see
   [After creating your project](#after-creating-your-project)).
2. Fill in the four intake files in `project/`:
   | File | What you write |
   |---|---|
   | `project/01-system-description.md` | What the system is, for whom, and why |
   | `project/02-platform.md` | **Web** or **desktop** (plus sub-options) |
   | `project/03-user-stories.md` | Initial user stories and/or concepts you already have in mind |
   | `project/04-constraints.md` | Rules: languages, git, CI/CD, testing, security, etc. |
3. Open Claude Code in the folder and run:
   ```
   /status
   /intake
   ```
4. Work through the phases. At the end of each phase run `/gate` to check exit
   criteria and approve the move to the next phase.

You don't have to fill in everything perfectly. `/intake` reviews the files,
points out gaps and asks you questions.

---

## The phases

| # | Phase | Command | Main output |
|---|---|---|---|
| 0 | Intake | `/intake` | Completed `project/*.md`, open questions resolved |
| 1 | Concept discovery | `/discover` | `design/concept-map.md` (inventory, story → concept trace) |
| 2 | Concept specification | `/specify [Concept]` | `design/concepts/<Concept>.concept.md` |
| 3 | Composition and architecture | `/compose` | `design/syncs/*.sync.md`, `design/architecture.md`, ADRs |
| 4 | Implementation plan | `/plan` | `phases/implementation-plan.md`, repo scaffolding, CI |
| 5 | Build | `/build [target]` | Concept modules, then syncs, then UI, test-first |
| 6 | Verify and release | `/verify` | Verification report, release notes |

Commands you can use in any phase:

| Command | Purpose |
|---|---|
| `/status` | Show current phase, progress and next step |
| `/gate` | Check the current phase's exit criteria and, with your approval, advance |
| `/revise <change>` | Change the design mid-flight (new story, concept split, etc.) and loop back safely |
| `/audit` | Run the `concept-auditor` subagent on the concepts and syncs |

Phase state is kept in `phases/STATUS.md`, so you can stop and resume across
sessions.

---

## Layout

```
.
├── CLAUDE.md                     # Standing instructions for Claude Code (read every session)
├── README.md
├── LICENSE                       # MIT-0
├── CONTRIBUTING.md               # Template-only: delete in your project
├── CODE_OF_CONDUCT.md            # Template-only: delete in your project
├── CHANGELOG.md                  # Template-only: delete or reset in your project
├── .github/                      # Template-only issue and PR templates
├── project/                      # YOUR INPUT: fill these in
│   ├── 01-system-description.md
│   ├── 02-platform.md
│   ├── 03-user-stories.md
│   └── 04-constraints.md
├── design/                       # Concept design artifacts (produced in phases 1-3)
│   ├── concept-map.md
│   ├── architecture.md
│   ├── concepts/
│   │   ├── _TEMPLATE.concept.md
│   │   └── _EXAMPLE_Reservation.concept.md
│   ├── syncs/
│   │   ├── _TEMPLATE.sync.md
│   │   └── _EXAMPLE_CancelReservation.sync.md
│   └── decisions/
│       └── _TEMPLATE.adr.md
├── phases/
│   ├── STATUS.md                 # Current phase + gate log (source of truth)
│   ├── 0-intake.md … 6-verify-release.md # Goal, inputs, steps, exit criteria per phase
│   └── implementation-plan.md    # Produced in phase 4
├── docs/
│   └── concept-design-primer.md  # Short reference on the method
└── .claude/
    ├── settings.json
    ├── commands/                 # Slash commands (/intake, /gate, …)
    └── agents/
        └── concept-auditor.md    # Read-only reviewer subagent
```

Files starting with `_` are templates or examples. Claude copies them; it
doesn't edit them.

---

## Customizing

- **Add or remove phases:** edit `phases/STATUS.md`, add a `phases/N-name.md`,
  and add a command in `.claude/commands/`.
- **Make gates stricter or looser:** edit the *Exit criteria* list in each
  phase file.
- **Change the spec notation:** edit `design/concepts/_TEMPLATE.concept.md`
  and the notation section of `docs/concept-design-primer.md`.

### After creating your project

Some files are only about maintaining this template. In your own project,
delete or replace them:

- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `CHANGELOG.md`
- `.github/ISSUE_TEMPLATE/` and `.github/pull_request_template.md`
- `LICENSE`: replace it with your project's license. The template is MIT-0,
  so you don't have to keep its copyright notice.

---

## Contributing

Improvements to the phases, commands, templates and primer are welcome. See
[CONTRIBUTING.md](CONTRIBUTING.md). Everyone taking part is expected to follow
the [Code of Conduct](CODE_OF_CONDUCT.md).

## Credits

The method comes from Daniel Jackson, *The Essence of Software* (Princeton
University Press, 2021), [essenceofsoftware.com](https://essenceofsoftware.com),
and Eagon Meng and Daniel Jackson, *What You See Is What It Does: A Structural
Pattern for Legible Software* (2025), which introduces synchronizations.

This is an independent project. It is not affiliated with or endorsed by the
authors or MIT.

## License

[MIT No Attribution (MIT-0)](LICENSE). You can use, copy and modify the
template without keeping the copyright notice.
