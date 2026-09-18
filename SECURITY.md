# Security policy

## Reporting a vulnerability

Do not open a public issue for a security problem.

Report it through GitHub's private vulnerability reporting on the affected
repository — the **Security** tab, then **Report a vulnerability**. If that is
unavailable to you, email it@viscohoreca.nl.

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
