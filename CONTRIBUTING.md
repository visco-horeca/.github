# Contributing

## Branches and pull requests

The default branch is `master` and it is protected: no direct pushes, no
force-pushes, no deletion. All changes land through a pull request with CI
green.

Pull requests currently need no approving review, because the organisation has
one committer. That changes to one required approval when a second person
joins. Review your own diff before merging regardless.

Branch names: `feat/short-description`, `fix/short-description`,
`chore/short-description`.

## Commit messages

Conventional Commits, matching what Dependabot already produces here:

- `feat:` new behaviour
- `fix:` bug fix
- `chore(deps):` dependency bump
- `chore(docker):` base image bump
- `chore(ci):` workflow or action bump
- `docs:` documentation only

## CI

Every repository runs its test suite on pull requests and on `master`. A job
added to CI must be added to that repository's required status checks in the
same pull request, otherwise it runs without gating anything.

Secret scanning runs on pull requests and weekly, and is deliberately not a
required check — it scans full history, so a failure usually means a credential
already committed needs rotating, not that this pull request is wrong.

## Dependencies

Dependabot opens grouped pull requests early on Monday, Europe/Amsterdam. Minor
and patch bumps arrive grouped per workspace; major bumps arrive alone, because
a major bump is a migration and deserves its own CI run and changelog read.

`npm audit --omit=dev --audit-level=high` blocks. The same audit across the
full tree is advisory: a high-severity advisory in a transitive dev dependency
never reaches a user and should not wedge unrelated pull requests.

## Node

Each repository pins the Node version its own Dockerfile uses. Do not unify
these across repositories without changing the Dockerfiles too — a version
difference between CI and the image is a real difference, not untidiness.

## Actions

Third-party actions are pinned to a full commit SHA with the version in a
trailing comment. A moving tag is a supply-chain risk; Dependabot moves the
pins.
