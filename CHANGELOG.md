# Changelog

All notable changes to this template are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the template uses
[Semantic Versioning](https://semver.org/).

If you created a project from this template, delete this file or reset it for
your own project.

## [Unreleased]

### Changed

- `.gitignore` now excludes `.claude/settings.local.json`, logs and editor folders.
- `project/04-constraints.md` suggests allowed dependency licenses.
- README links point to `federico-ricca/concept-design-template`; Code of Conduct has a contact address.

## [0.1.0] - 2026-12-11

### Added

- Gated seven-phase workflow (intake → verify and release) with
  `phases/STATUS.md` as the source of truth.
- Slash commands: `/intake`, `/discover`, `/specify`, `/compose`, `/plan`,
  `/build`, `/verify`, `/status`, `/gate`, `/revise`, `/audit`.
- `concept-auditor` read-only subagent.
- Templates for concepts, syncs and ADRs, with a `Reservation` /
  `CancelReservation` example.
- Concept Design primer.
- Open-source project files: license (MIT-0), contributing guide, code of
  conduct, issue and pull request templates.
