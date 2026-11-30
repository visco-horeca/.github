# Contributing

## If you do not have write access

Open an issue. That is the contribution path for everyone outside the
committers, and it is the useful one: a good issue describes something only you
saw, while a patch still has to be read, tested and maintained by someone who
knows the repository.

Do not open pull requests. Private repositories here cannot be forked and
`master` takes no direct pushes, so there is nowhere for one to come from. If
you think a change is small enough that you could write it yourself, say so in
the issue and wait for an answer.

One issue per problem. Two problems in one issue means one of them is forgotten
when the other is closed.

Use the forms. A bug report needs what you saw, what you expected instead, and
the steps that got you there. A feature request needs the situation that is
hard today, described before any solution. Blank issues are turned off
deliberately.

Name the repository and the environment. An issue filed against the wrong
repository costs more to route than it did to write.

Keep credentials, tokens, customer data and guest data out of issues. A token
pasted into an issue has to be rotated even after the issue is deleted. For a
security problem, use private vulnerability reporting through the Security tab
rather than an issue.

## Issues written with an AI assistant

Using one is fine. Two things go wrong with the output, and both are yours to
catch before you file.

Accuracy. An assistant will describe behaviour it never observed, name files
that do not exist and invent plausible error messages. Report what you saw
yourself, and when you are passing on something the assistant told you, say so.

Length. A generated issue runs several screens and buries the one fact that
matters. Cut it back to what you saw, what you expected and where. Leave out a
generated explanation of the cause: a confident wrong diagnosis takes longer to
unpick than no diagnosis.

Do not attach generated patches, diffs or rewritten files unless someone asked
for them. They look like finished work, and reading one takes longer than
writing the change.

"The nightly sync failed twice this week and I do not know why" is a usable
issue. "The sync layer is fundamentally broken" is not, unless you can show it.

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
