# Security policy

## Reporting a vulnerability

Do not open an issue for a security problem, public or private.

Email it@viscohoreca.nl.

Most repositories in this organisation are private. GitHub's private
vulnerability reporting is not available in a private repository, so those
repositories have nothing to report through: the **Security** tab offers no
**Report a vulnerability** there. Email is the route that works everywhere.

On a public repository, private vulnerability reporting through the **Security**
tab is also fine if you prefer it.

Please include what you found, the steps to reproduce it, and what an attacker
could do with it. You will get an acknowledgement within five working days.

## Supported versions

These are internal applications deployed from their default branch. Only the
currently deployed revision is supported; there are no maintained older
releases.

## What we run

- Dependabot security and version updates on every repository.
- TruffleHog secret scanning on every pull request and weekly against full
  history.
- Blocking `npm audit` against production dependencies in CI.

A secret that reaches any branch is considered exposed and must be rotated,
even if the commit is later removed. Rewriting history is not a substitute for
rotating the credential.
