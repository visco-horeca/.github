# AGENTS.md Split by Access Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Install the split-by-access `AGENTS.md` in eleven `visco-horeca`
repositories, add a `follow-up` label where issues are enabled, and leave
`rating-glance` and `visco-website` untouched.

**Architecture:** One file content, pushed through the GitHub Contents API.
Because a git blob sha is a hash of content alone, every correct copy lands on
the same sha, and sha equality is the verification for the whole rollout. The
organisation ruleset "Baseline protection" requires a pull request on every
default branch with no bypass actors, so all eleven repositories take a branch,
a pull request and whatever status checks that repository gates on. No
repository requires an approving review.

**Tech Stack:** `gh` CLI (authenticated as `bardesss`, scopes include `repo`),
GitHub Contents API, GitHub Issues labels API.

**Spec:** `2026-11-30-agents-md-split-by-access-design.md` (committed to
`visco-horeca/.github` at `docs/superpowers/specs/`)

## Global Constraints

- The file content is exactly the local `AGENTS.md` prepared for this change.
  Its git blob sha is `5758bf61ef2e27109b7bcd8de0f65be2d9bf95f1`, 3769 bytes,
  LF line endings, final byte `0a`. Every installed copy must report that sha.
- The current blob in all twelve repositories is
  `dcfc688fb563670bf9068c676bfb2b73e954c111`. A Contents API update must pass
  the sha it is replacing.
- `rating-glance` is public and ends with no agent instructions file: `AGENTS.md`
  and `CLAUDE.md` were removed from it rather than updated. It is not touched by
  Tasks 1 to 3.
- `visco-website` is empty and is not initialised by this change.
- `CLAUDE.md` is a one-line pointer to `AGENTS.md` in every repository and does
  not change.
- Default branches differ: `master` in `.github`, `visco-sync`, `visco-lab`,
  `visco-rsvp`, `visco-brand`, `ovino`; `main` in `visco-repo-template`,
  `visco-pulse`, `visco-design`, `visco-move`, `visco-analytics`. Each branch is cut from the repository
  default head, and every content push names the branch explicitly.
- Branch names are `chore/short-description`; commit messages follow
  Conventional Commits.
## Review Focus

- **CRLF corruption.** The file is authored on Windows. A copy pushed with CRLF
  endings lands on a different sha and silently breaks the "all copies
  identical" property. Verified in Task 1, Step 1, before anything is pushed.
- **A required check that never reports.** A workflow with a path filter will
  not run on a change to `AGENTS.md` alone, and a required check that never
  reports leaves the pull request permanently unmergeable. The answer is to
  leave it open and report it, never to weaken the ruleset. Covered in Task 2,
  Step 4.
- **A stale replacement sha.** If a repository's `AGENTS.md` is no longer
  `dcfc688`, the API returns 409 on the content update. Re-read that file and
  look at what changed rather than forcing it. Covered in Task 2, Step 1.
- **`follow-up` already existing.** The labels API returns 422 for a duplicate
  name. That means the task is already satisfied and is not a failure. Covered
  in Task 3, Step 3.
- **`visco-repo-template` has issues disabled.** It receives the file but no
  label, and generating a repository from a template does not copy labels, so
  new repositories need the label created with them. Covered in Task 3, Step 1.

---

### Task 1: Canonical files in `.github`

`visco-horeca/.github` holds the source of truth and carries the new
`AGENTS.md`, the design document and this plan. It has no required status
checks, so it is the cheapest place to prove the branch-and-pull-request
mechanism before any CI time is spent elsewhere.

**Files:**
- Modify: `visco-horeca/.github` `AGENTS.md` (replacing blob `dcfc688`)
- Create: `visco-horeca/.github` `docs/superpowers/specs/2026-11-30-agents-md-split-by-access-design.md`
- Create: `visco-horeca/.github` `docs/superpowers/plans/2026-11-30-agents-md-split-by-access-plan.md`

**Interfaces:**
- Produces: the blob sha every later copy is checked against,
  `5758bf61ef2e27109b7bcd8de0f65be2d9bf95f1`.

- [ ] **Step 1: Verify the local file before pushing anything**

```bash
git hash-object AGENTS.md          # expect 5758bf61ef2e27109b7bcd8de0f65be2d9bf95f1
wc -c < AGENTS.md                  # expect 3769
file AGENTS.md                     # must not say "CRLF line terminators"
```

Expected: sha matches, 3769 bytes, no CRLF. Stop if any of the three disagrees.

- [ ] **Step 2: Create the branch from the default head**

```bash
b=$(gh api repos/visco-horeca/.github --jq .default_branch); sha=$(gh api repos/visco-horeca/.github/git/ref/heads/$b --jq .object.sha); gh api --method POST repos/visco-horeca/.github/git/refs -f ref=refs/heads/chore/agents-md-split-by-access -f sha=$sha
```

- [ ] **Step 3: Push the three files to that branch**

One PUT each, all with `-f branch=chore/agents-md-split-by-access`. `AGENTS.md`
passes `-f sha=dcfc688fb563670bf9068c676bfb2b73e954c111`; the two documents are
new and pass no sha. Commit messages: `docs: split AGENTS.md by repository
access`, `docs: add AGENTS.md split-by-access design`, `docs: add AGENTS.md
split-by-access rollout plan`.

- [ ] **Step 4: Open the pull request and verify its diff**

Title `docs: split AGENTS.md by repository access`. The body follows the
repository's pull request template and says plainly that no tests apply to a
documentation-only change.

```bash
gh pr diff <number> --repo visco-horeca/.github --name-only
```

Expected: the three paths, nothing else.

- [ ] **Step 5: Merge and verify the installed file**

```bash
gh pr merge <number> --repo visco-horeca/.github --squash --delete-branch
gh api repos/visco-horeca/.github/contents/AGENTS.md --jq .sha
gh api repos/visco-horeca/.github/contents/AGENTS.md --jq .content | base64 -d | diff - AGENTS.md
```

Expected: `5758bf61ef2e27109b7bcd8de0f65be2d9bf95f1`, and `diff` silent.

---

### Task 2: The ten remaining repositories

Same shape as Task 1, repeated. Required checks differ per repository and a
documentation-only pull request still has to satisfy them.

**Files:**
- Modify: `AGENTS.md` in `visco-repo-template`, `visco-pulse`, `visco-brand`,
  `visco-design`, `visco-analytics`, `visco-lab`, `visco-rsvp`, `visco-sync`,
  `visco-move`, `ovino`, each via branch `chore/agents-md-split-by-access`

**Interfaces:**
- Consumes: the expected blob sha from Task 1,
  `5758bf61ef2e27109b7bcd8de0f65be2d9bf95f1`.

Required checks, in ascending order of wait:

| Repository | Required checks |
|---|---|
| `visco-repo-template`, `visco-pulse` | none |
| `visco-brand` | `build` |
| `visco-design`, `visco-analytics` | `test` |
| `visco-lab` | `backend`, `frontend` |
| `visco-rsvp` | `backend`, `frontend`, `audit` |
| `ovino` | `Theme logic`, `Manifest matches vendored files` |
| `visco-sync` | `Frontend`, `Backend`, `MCP` |
| `visco-move` | `Backend tests`, `Frontend tests`, `Backend image builds` |

- [ ] **Step 1: Confirm each target still holds `dcfc688`**

```bash
for r in visco-repo-template visco-pulse visco-brand visco-design visco-analytics visco-lab visco-rsvp visco-sync visco-move ovino; do echo "$r $(gh api repos/visco-horeca/$r/contents/AGENTS.md --jq .sha)"; done
```

Expected: `dcfc688fb563670bf9068c676bfb2b73e954c111` ten times.

- [ ] **Step 2: Branch, push, open the pull request, per repository**

The three calls from Task 1, Steps 2 to 4, with the repository name changed and
only `AGENTS.md` in the push. Take the repositories with no required checks
first, so a mechanical error shows up before any CI time is spent.

- [ ] **Step 3: Verify each diff is one file**

```bash
gh pr diff <number> --repo visco-horeca/<repo> --name-only
```

Expected: `AGENTS.md` alone, in every pull request.

- [ ] **Step 4: Watch checks and merge each when green**

```bash
gh pr checks <number> --repo visco-horeca/<repo> --watch
```

A required check that never reports means its workflow has a path filter that a
documentation-only change does not match. That pull request cannot be merged
without changing the ruleset, so leave it open, record it, and report it rather
than weakening the gate.

Merge with `gh pr merge --squash --delete-branch`. Never merge a red pull
request.

- [ ] **Step 5: Verify all eleven copies by sha**

```bash
for r in .github visco-repo-template visco-pulse visco-brand visco-design visco-analytics visco-lab visco-rsvp visco-sync visco-move ovino; do echo "$r $(gh api repos/visco-horeca/$r/contents/AGENTS.md --jq .sha)"; done
```

Expected: `5758bf61ef2e27109b7bcd8de0f65be2d9bf95f1` eleven times.

---

### Task 3: The `follow-up` label

The file's leftovers section tells an agent to label follow-up issues
`follow-up`. The label does not exist in any repository yet.

**Files:**
- Modify: labels in `.github`, `visco-pulse`, `visco-sync`, `visco-design`,
  `visco-move`, `visco-analytics`, `visco-lab`, `visco-rsvp`, `visco-brand`,
  `ovino`

- [ ] **Step 1: Confirm which repositories can hold it**

```bash
for r in .github visco-pulse visco-sync visco-design visco-move visco-analytics visco-lab visco-rsvp visco-brand ovino visco-repo-template; do echo "$r $(gh api repos/visco-horeca/$r --jq .has_issues)"; done
```

Expected: `true` for the ten targets and `false` for `visco-repo-template`,
which is skipped.

- [ ] **Step 2: Create the label in the ten**

```bash
gh label create follow-up --repo visco-horeca/visco-pulse --color 5319e7 --description "Left behind by earlier work, not yet picked up"
```

- [ ] **Step 3: Treat a duplicate as satisfied**

A 422 naming `already_exists` means the label is present. Record it and carry
on; it is not a failure.

- [ ] **Step 4: Verify**

```bash
for r in .github visco-pulse visco-sync visco-design visco-move visco-analytics visco-lab visco-rsvp visco-brand ovino; do echo "$r $(gh label list --repo visco-horeca/$r --search follow-up --json name --jq '.[].name')"; done
```

Expected: `follow-up` in all ten.

- [ ] **Step 5: Confirm the two exclusions are untouched**

```bash
gh api repos/visco-horeca/rating-glance/contents/AGENTS.md --jq .sha
```

Expected: `dcfc688fb563670bf9068c676bfb2b73e954c111`, unchanged.
`visco-website` is still empty and has no `AGENTS.md`.
