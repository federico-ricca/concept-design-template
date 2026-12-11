# 04 · Development Rules and Constraints

> These are **binding** on Claude Code. Fill in what matters to you, write
> `n/a` for what doesn't apply, and leave `TBD` where you want Claude to
> propose something during `/intake` or `/plan`.

## Languages and runtime
| Item | Rule |
|---|---|
| Primary language(s) + version |  |
| Runtime / SDK version |  |
| Package manager |  |
| Languages / frameworks **not** allowed |  |

## Architecture rules
- [x] One module per concept; concept modules never import each other *(template default)*
- [x] Cross-concept behavior only in syncs *(template default)*
- [ ] Persistence approach: 
- [ ] Additional patterns required or forbidden: 

## Code style and quality
| Item | Rule |
|---|---|
| Formatter |  |
| Linter + ruleset |  |
| Type checking | strict / normal / n/a |
| Naming conventions |  |
| Max function/file size (if any) |  |
| Comments / docstrings policy |  |

## Testing
| Item | Rule |
|---|---|
| Test framework |  |
| Required test types | unit / concept principle / sync / integration / e2e |
| Coverage threshold |  |
| Test-first required? | yes / no |
| E2E tool (web: Playwright/Cypress; desktop: …) |  |

## Git
| Item | Rule |
|---|---|
| Default branch | main |
| Branching model | trunk-based / GitHub Flow / Git Flow |
| Branch naming | e.g. `feat/<concept>-<short>`, `fix/…` |
| Commit convention | e.g. Conventional Commits |
| Commit granularity | e.g. one concept or sync per commit |
| Can Claude commit? | yes / ask first / no |
| Can Claude push / open PRs? | yes / ask first / no |
| PR requirements | reviews, checks, template |
| Signed commits? |  |

## CI/CD
| Item | Rule |
|---|---|
| CI provider | GitHub Actions / GitLab CI / … |
| Required checks on PR | lint, typecheck, test, build, architecture check |
| Environments | dev / staging / prod |
| Deployment / release method |  |
| Versioning | SemVer / CalVer |
| Release notes / changelog |  |

## Dependencies
| Item | Rule |
|---|---|
| Adding a dependency | free / ask first / allow-list only |
| Licenses allowed | e.g. MIT, Apache-2.0, BSD-2/3-Clause, ISC; ask before copyleft (GPL, AGPL, LGPL) |
| Pinning / lockfile policy |  |
| Vulnerability scanning |  |

## Security and privacy
- Secrets handling: 
- Personal data / GDPR considerations: 
- Authn/authz requirements: 
- Threat model needed? yes / no

## Performance and operations
- Performance budgets: 
- Logging / observability: 
- Error reporting: 

## Documentation
- Required docs (README, API docs, ADRs, user docs): 
- Language of docs/code comments: 

## Other rules for Claude Code
- 

---
_Intake status:_ ☐ draft ☐ reviewed by Claude ☐ approved
