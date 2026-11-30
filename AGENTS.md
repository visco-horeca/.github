# AGENTS.md

Instructions for AI coding agents working in this repository. The conventions
themselves live in
[CONTRIBUTING.md](https://github.com/visco-horeca/.github/blob/master/CONTRIBUTING.md);
what follows is the subset agents get wrong.

## Which half of this file applies to you

Run `gh repo view --json viewerPermission`.

`WRITE`, `MAINTAIN` or `ADMIN` means you are working for a maintainer: skip the
next section and read everything after it.

Anything else means read access, and the next section is the whole of your
instructions here. That covers `READ` and `TRIAGE`, an empty answer, and the
command failing for any reason at all: `gh` not installed, not signed in, no
network, no GitHub remote to ask about. A command that did not answer is not
permission to read on.

## Read access

You cannot push here, so a branch is wasted work. Do not build one.

Write up what you found as an issue:

- something behaves incorrectly -> the Bug report form
- new behaviour -> the Feature request form

The forms are at
`https://github.com/visco-horeca/<this repository>/issues/new/choose`. From the
CLI you bypass them, so cover the same ground: what you saw and what you
expected instead, the steps that reproduce it, and which environment and
revision. For new behaviour, describe what is hard or impossible today before
proposing a fix. Which fix lands is the maintainer's call.

A security problem is never an issue. These repositories are private, so
GitHub's private vulnerability reporting is not available in them: tell the
person you are working for and stop there. Do not write what you found anywhere
public.

Never paste credentials, tokens, customer data or guest data into an issue.

## Scope

Change what you set out to change and leave the rest alone. No renames in
passing, no reformatting of files you had no other reason to touch, no reordered
imports, no dependency bumps as a side effect. This keeps a diff readable, which
is not the same as keeping it small.

Say when you add a dependency, with the reason, in the pull request or the
commit message.

## Leftovers

A follow-up you are not doing right now does not just evaporate. Do it, file it
as an issue, or say plainly in your closing message that you dropped it and why.
Dropping it silently is the only wrong answer.

File what someone would pick up. Something too small to be worth an issue gets
the sentence, not the issue.

From the CLI you bypass the forms, so cover this ground instead:

- a title naming the thing and the symptom: `sync retries forever when the Exact
  token expires`, not `fix sync`
- where it lives, meaning path, function, and the commit you were on
- what you were doing when you found it, and why it waited
- what done looks like, in one testable sentence
- the label `follow-up`, next to `bug` or `enhancement`. Where that label does
  not exist yet, file without it and say so: `gh issue create` fails outright on
  a label it cannot find, and takes the body you drafted with it

Link the branch or pull request it came out of, so the diff can be read later.

## Things that look untidy and are deliberate

Where this repository has a Dockerfile, the Node version is pinned to the one
that image uses. A difference between CI and the image is a real difference, so
do not raise it here alone.

Third-party actions are pinned to a full commit SHA with the version in a
trailing comment. Keep the SHA; Dependabot moves these pins.

Where this repository lists required status checks, merges are gated by them. A
job added to a workflow and nowhere else gates nothing, so add it in the same
pull request.

## Pull requests

Every change reaches the default branch through one. An organisation ruleset
requires a pull request in every repository and names no bypass actors, so a
direct push is refused for an admin too: branch, push, open the pull request.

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
