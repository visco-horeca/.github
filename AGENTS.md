# AGENTS.md

Instructions for AI coding agents working in this repository. The conventions
themselves live in
[CONTRIBUTING.md](https://github.com/visco-horeca/.github/blob/master/CONTRIBUTING.md);
what follows is the subset agents get wrong.

## Which half of this file applies to you

Run `gh repo view --json viewerPermission`.

`READ` or `NONE`: the next section is the whole of your instructions here. Stop
after it.

`WRITE`, `MAINTAIN` or `ADMIN`: you are working for a maintainer. Skip the next
section and read everything after it.

## Read access

You cannot push here, so a branch is wasted work. Do not build one.

Write up what you found as an issue:

- something behaves incorrectly -> the Bug report form
- new behaviour -> the Feature request form
- a security problem -> not an issue at all; see SECURITY.md and use private
  vulnerability reporting

Open it through the form in the browser where you can. From the CLI you bypass
the form, so cover the same ground: what you saw and what you expected instead,
the steps that reproduce it, and which environment and revision. For new
behaviour, describe what is hard or impossible today before proposing a fix.
Which fix lands is the maintainer's call.

Never paste credentials, tokens, customer data or guest data into an issue.

## Scope

Change what you set out to change and leave the rest alone. No renames in
passing, no reformatting of files you had no other reason to touch, no reordered
imports, no dependency bumps as a side effect. This keeps a diff readable, which
is not the same as keeping it small.

Say when you add a dependency, with the reason, in the pull request or the
commit message.

## Leftovers

A follow-up you are not doing right now becomes an issue before you stop. Doing
neither is the only wrong answer.

File only what someone would pick up. An issue nobody will ever take is noise.

From the CLI you bypass the forms, so cover this ground instead:

- a title naming the thing and the symptom: `sync retries forever when the Exact
  token expires`, not `fix sync`
- where it lives, meaning path, function, and the commit you were on
- what you were doing when you found it, and why it waited
- what done looks like, in one testable sentence
- the label `follow-up`, next to `bug` or `enhancement`

Link the branch or pull request it came out of, so the diff can be read later.

## Things that look untidy and are deliberate

Where this repository has a Dockerfile, the Node version is pinned to the one
that image uses. A difference between CI and the image is a real difference, so
do not raise it here alone.

Third-party actions are pinned to a full commit SHA with the version in a
trailing comment. Keep the SHA; Dependabot moves these pins.

Merges are gated by the jobs listed in required status checks. A job added to a
workflow and nowhere else gates nothing, so add it in the same pull request.

## Pull requests

Branches are `feat/short-description`, `fix/short-description` or
`chore/short-description`. Commit messages follow Conventional Commits.

Run whatever tests this repository has before opening one, and say in the
description what you ran. If you could not run them, write that instead of
wording that implies you did.

One concern per pull request, and a diff one person can read in a sitting, both
hold when someone else will review it. When the author and the reviewer are the
same person they are preferences: shape the work that way where it is free, and
do not stop working to satisfy them.

## Never

Commit secrets, tokens, `.env` files, customer data or guest data. Secret
scanning reads full history, so a leak means rotating the credential rather than
reverting the commit.

State that something works when you have not watched it work.
