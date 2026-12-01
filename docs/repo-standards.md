# Repository standards

What every repository in this organisation is expected to have. Written down so
that a gap is visible rather than discovered.

## Branch protection

The default branch is protected by the organisation ruleset `Baseline
protection`, which applies to every repository including ones created later:

- cannot be deleted
- cannot be force-pushed
- changes require a pull request (`required_approving_review_count: 0`)

There are no bypass actors. The organisation owner is subject to these rules.

## Required status checks

Set per repository, because CI job names differ. A job reports its `name:` if it
has one, otherwise its job id. Measured 1 December 2026 from each repository's
rulesets and classic branch protection.

| Repo | Contexts | Set in |
| --- | --- | --- |
| `visco-sync` | `Frontend`, `Backend`, `MCP` | ruleset and classic |
| `visco-rsvp` | `backend`, `frontend`, `audit` | ruleset |
| `visco-move` | `Backend tests`, `Frontend tests`, `Backend image builds` | ruleset |
| `ovino` | `Theme logic`, `Manifest matches vendored files` | ruleset |
| `visco-lab` | `backend`, `frontend` | ruleset and classic |
| `visco-design` | `test` | ruleset |
| `visco-analytics` | `test` | ruleset |
| `visco-brand` | `build` | classic only |
| `visco-pulse`, `visco-repo-template`, `.github` | none | — |

Adding a CI job without adding it here produces a job that runs and gates
nothing.

The reverse is worth knowing too: a job that is red and is not in this table
blocks nothing. `visco-sync` runs `Audit` and `visco-rsvp` requires its own
`audit`, which look alike and are not. Read the table before concluding that a
red check is what is holding a pull request.

A repository with no required contexts is not unprotected. The organisation
ruleset still requires a pull request on its default branch.

## Secret scanning

Every repository calls the reusable workflow:

```yaml
jobs:
  scan:
    uses: visco-horeca/.github/.github/workflows/secret-scan.yml@master
```

Not a required status check. See `CONTRIBUTING.md` for why.

## Dependencies

Dependabot, grouped per workspace, weekly on Monday 06:00 Europe/Amsterdam.
Major bumps are excluded from the groups so each arrives alone.

`npm audit --omit=dev --audit-level=high` blocks per workspace; the full-tree
audit is advisory.

## Inherited files

`SECURITY.md`, `CONTRIBUTING.md` and the issue and pull request templates are
not present in individual repositories. GitHub inherits them from the public
`visco-horeca/.github` repository. A repository only needs its own copy if it
needs to differ.

## Agent instructions

Every private repository carries `AGENTS.md`, identical in all of them, with
`CLAUDE.md` as a one-line pointer to it. It is not inherited: a copy lives in
each repository, so a change has to be pushed to all of them and the copies are
verified by git blob sha rather than by eye.

`rating-glance`, the only public repository, deliberately carries neither.
`AGENTS.md` described internal arrangements — required status check names, which
Dockerfile each Node version matches, how Dependabot moves action SHAs — none of
it useful to an outside reader, and the two-audience version written for the rest
of the estate tells a reader that these repositories are private, which is false
there. See `docs/superpowers/specs/2026-11-30-agents-md-split-by-access-design.md`.

## Labels

Every repository with issues enabled carries `follow-up`, colour `5319e7`,
described as "Left behind by earlier work, not yet picked up". `AGENTS.md` tells
an agent to label leftover work with it, and `gh issue create` fails outright on
a label it cannot find, discarding the body it had drafted.

GitHub has no organisation-level default labels, and creating a repository from
a template copies files but not labels, so this is set per repository:

```
gh label create follow-up --repo visco-horeca/<repo> --color 5319e7 \
  --description "Left behind by earlier work, not yet picked up"
```

`visco-repo-template` has issues disabled and therefore has no labels at all.

## Known gaps

- No linter. No repository has an ESLint config; introducing one is a refactor
  with its own plan, not a rule to switch on.
- No `CODEOWNERS`. Meaningless with one committer; add it alongside the move to
  one required approval.
- Node versions differ (22 on `visco-sync` and `visco-rsvp`, 26 on
  `visco-lab`). Each matches its own Dockerfile.
