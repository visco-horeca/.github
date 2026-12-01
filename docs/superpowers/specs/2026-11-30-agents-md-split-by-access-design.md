# AGENTS.md: split by access

Date: 2026-11-30
Status: approved 2026-11-30

## Intent

`AGENTS.md` currently gates every agent behind an issue before any work starts:

> Work from an issue. If none covers what you are about to do, write the issue
> and stop there.

The intended audience for that gate is one invited member who will land with
**read** access, so that bugs and feature requests arrive as issues. The actual
audience is the owner, because he is the only member of the org today and the
only person whose agents read the file. The gate therefore costs the owner on
every session and constrains the member not at all.

Two further rules were written for contributors and land on the owner instead:
the `git push` probe at the top of the file, and "Adding a dependency is a
proposal, so make it in the issue with the reason."

This change points the issue route at the member and takes it off the owner,
while keeping something the owner does want: leftovers and follow-ups he does
not pick up immediately should end up as issues rather than evaporating.

## Why now

The member has not arrived yet and the trackers are empty. Both the file and the
labelling convention can be set before anything accumulates under the old rules.

## Goals

- A read-access agent is told, in the file it will actually read, to open an
  issue, which form to use, and what to put in it.
- A maintainer agent is not gated before starting work.
- A follow-up or leftover the owner does not do immediately becomes an issue
  that can be judged and fixed cold, weeks later.
- All eleven installed copies of the file stay byte-identical.

## Non-goals

- Changing `CONTRIBUTING.md`, the issue forms, `SECURITY.md` or the PR template.
  The forms already require what makes a bug reproducible and a feature request
  arguable.
- Enforcing anything mechanically. Branch protection, required checks and
  CODEOWNERS are out of scope here.
- Restructuring the repo-standards documentation.

## Anti-goals

Things that would make this a failure even if the file reads well:

- The owner's agents stopping to ask for an issue before doing work he just
  asked for.
- A tracker filling with agent-generated follow-ups nobody will ever take.
- Twelve copies drifting apart, so that the rules depend on which repo an agent
  happens to be in.

## Constraints

- `AGENTS.md` is read from the working tree, and GitHub's `.github` repository
  does not propagate it the way it propagates community health files. Each repo
  needs its own copy; keeping them identical means copying.
- `blank_issues_enabled: false` only governs the web UI. The REST API ignores
  it, so anything filed with `gh issue create` bypasses the forms. Any rule that
  depends on the forms has to restate its requirements for CLI use.
- A read-access agent cannot be forced to obey a text file. GitHub refusing the
  push is the actual enforcement; the file only has to make the right next step
  obvious once that happens.
- There is no `follow-up` label in any repo. Labels are the stock GitHub set
  plus `accessibility`.

## Approaches

Three were considered.

1. **Split by access inside `AGENTS.md`** — chosen. The file opens with a
   permission check, then a read-access section, then the maintainer material
   with the gate removed. The guidance sits where the member's agent will read
   it, and the split survives an agent that never thinks to check permissions,
   because the check is the first instruction in the file.

2. **Facts in `AGENTS.md`, contributor path in `CONTRIBUTING.md`.** Cleaner
   separation, and `CONTRIBUTING.md` already covers the org from `.github`.
   Rejected because an agent reads `AGENTS.md` and may never open
   `CONTRIBUTING.md`, which would lose the one piece of guidance this change
   exists to deliver.

3. **Minimal cut:** delete the three gating lines, add the leftovers rule, leave
   everything else. Rejected because it keeps "one concern per branch" and "keep
   the diff small enough for one person to read in a sitting" pointed at the
   owner, which is the other half of the complaint.

## The design

Replace `AGENTS.md` with the version in `AGENTS.md` beside this document. The
changes against the current file:

- **New first section, "Which half of this file applies to you."**
  `gh repo view --json viewerPermission`. `READ` or `NONE` sends the agent to
  the read-access section and stops it there; `WRITE`, `MAINTAIN` or `ADMIN`
  sends it past that section into the rest. This replaces the `git push` probe,
  which asked an agent to attempt a write in order to learn whether it could
  write.

- **New "Read access" section.** Do not build a branch. Which form for which
  kind of report, security problems routed to private reporting, and the fields
  to cover when filing from the CLI, where the form is bypassed. Carries the
  no-credentials-in-issues line.

- **"Before you change anything" deleted.** Both of its rules move: the push
  probe is replaced by the permission check, and the issue gate becomes the
  read-access route plus the leftovers rule.

- **"Scope" kept, reframed.** The list of incidental changes to avoid stands as
  it was. The sentence about dependency additions becomes a disclosure in the
  pull request or commit message rather than a proposal to be approved first.

- **New "Leftovers" section.** A follow-up not being done now becomes an issue
  before stopping. Only file what someone would pick up. The required ground for
  a CLI-filed issue: a title naming thing and symptom, path and function and the
  commit, what was being done when it was found and why it waited, what done
  looks like in one testable sentence, and a `follow-up` label. Link the branch
  or PR it came from.

- **"Things that look untidy and are deliberate" unchanged.**

- **"Pull requests" kept, softened.** Branch names, Conventional Commits and the
  honesty rule about tests stand. One concern per PR and a readable diff now
  apply when someone else will review; when author and reviewer are the same
  person they are preferences, and explicitly not a reason to stop working.

- **"Never" unchanged.**

A `follow-up` label is created in the eleven repos that have issues, so these
can be filtered apart from reported bugs.

## Rollout

Eleven repositories plus `.github` held the same blob, `dcfc688`, as did
`rating-glance` before its copy was removed. The new file
goes to `.github` and `visco-repo-template` first, then to nine more, so every
copy ends on the same new sha,
`5758bf61ef2e27109b7bcd8de0f65be2d9bf95f1`: `visco-pulse`, `visco-sync`,
`visco-design`, `visco-move`, `visco-analytics`, `visco-lab`, `visco-rsvp`,
`visco-brand` and `ovino`.

Two repositories are excluded by decision:

- `rating-glance` is public and gets no agent instructions file at all. The
  split-by-access version is wrong there, since it tells a reader these
  repositories are private and that private vulnerability reporting is
  unavailable, both false for a public repository; and the strict file it had
  described internal arrangements — required check names, Dockerfile Node pins,
  how Dependabot moves action SHAs — in a public place, with nothing in it for
  an outside reader. `AGENTS.md` and `CLAUDE.md` were removed from it instead.
- `visco-website` is empty and gets nothing. It is not initialised by this
  change.

Every repository needs a pull request. The organisation ruleset "Baseline
protection" targets `~DEFAULT_BRANCH` everywhere, requires a pull request and
names no bypass actors, so a direct commit to a default branch is refused for
an admin as well. Four repositories additionally carry classic branch
protection, and eight carry repository rulesets with required status checks, so
a documentation-only pull request still has to pass whatever that repository
gates on:

| Repository | Required checks |
|---|---|
| `.github`, `visco-repo-template`, `visco-pulse` | none |
| `visco-brand` | `build` |
| `visco-design`, `visco-analytics` | `test` |
| `visco-lab` | `backend`, `frontend` |
| `visco-rsvp` | `backend`, `frontend`, `audit` |
| `visco-sync` | `Frontend`, `Backend`, `MCP` |
| `visco-move` | `Backend tests`, `Frontend tests`, `Backend image builds` |
| `ovino` | `Theme logic`, `Manifest matches vendored files` |

No repository requires an approving review, so these pull requests are not
blocked on a second person.

Default branches are mixed, `master` in six repositories and `main` in five, so
each branch is cut from that repository's own default head.

The `follow-up` label is created in the nine product repositories plus
`.github`, all of which have issues enabled. `visco-repo-template` has issues
disabled and gets no label. Generating a repository from a template does not
copy labels either, so a new repository needs the label created alongside it.

`CLAUDE.md` in each repository is a one-line pointer to `AGENTS.md` and does not
change.

This document is committed to `visco-horeca/.github` at
`docs/superpowers/specs/2026-11-30-agents-md-split-by-access-design.md`, and the
rollout plan beside it at
`docs/superpowers/plans/2026-11-30-agents-md-split-by-access-plan.md`.

## Left to the builder

- Commit message wording and whether the commits reference this document.
- Label colour and description for `follow-up`.
