# Contributing

Thanks for helping improve the Concept Design template. This file is about
working on **the template itself**. If you created a project from the template,
you can delete this file.

## What we welcome

- Fixes to phase files, slash commands, the auditor agent or templates
  (unclear wording, missing steps, inconsistencies between files).
- Improvements to `docs/concept-design-primer.md`: corrections, clearer
  explanations, better examples. Write in your own words and cite sources;
  don't copy text from books or papers.
- New `_EXAMPLE_*` concepts or syncs that show a familiar, generic concept.
- Reports of Claude Code misbehaving while following the workflow (skipping a
  gate, editing a `_` file, putting glue logic inside a concept, …).

For larger changes, such as adding or removing a phase or changing the spec
notation, open an issue first so we can discuss the design.

## Working on the template with Claude Code

The root `CLAUDE.md` is written for **projects created from the template**. It
tells Claude to enforce phase discipline and to work only on the current phase.
When you edit the template itself, start your session with something like:

> You are editing the template, not running a project. Ignore phase
> discipline and don't fill in `project/*.md` or `phases/STATUS.md`.

## Keep the blank state blank

These files must stay in their unfilled, template state in every commit:

- `project/*.md` (intake files)
- `phases/STATUS.md` (phase 0, `last_updated: YYYY-MM-DD`, empty logs)
- `phases/implementation-plan.md`, `design/concept-map.md`,
  `design/architecture.md`

Don't commit `.claude/settings.local.json` or anything personal.

## Keep files consistent

A change in one place often needs matching changes elsewhere. Before opening a
pull request, check:

- [ ] Phase files (`phases/N-*.md`), their slash commands
      (`.claude/commands/*.md`) and the phase table in `README.md` agree.
- [ ] Exit criteria in the phase files match what `/gate` and
      `phases/STATUS.md` expect.
- [ ] Rules in `CLAUDE.md`, the primer and `.claude/agents/concept-auditor.md`
      don't contradict each other.
- [ ] The *Layout* tree in `README.md` reflects added or removed files.
- [ ] `CHANGELOG.md` has an entry under *Unreleased*.

## Pull requests

1. Fork the repository and create a branch (`fix/<short>`, `feat/<short>`,
   `docs/<short>`).
2. Keep each pull request focused on one change.
3. Describe what changed and why. If it changes Claude's behavior, say how you
   tested it, e.g. "ran `/intake` and `/gate` on a sample project".

## License

By contributing, you agree that your contributions are licensed under the
[MIT No Attribution license](LICENSE) that covers this project.

## Code of conduct

This project follows the [Code of Conduct](CODE_OF_CONDUCT.md).
