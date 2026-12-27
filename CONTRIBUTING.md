# Contributing

## Source of truth
The main branch is the repository source of truth. Sync before local work:

    git pull --ff-only origin main

Do not force-push or rewrite shared history.

## Commit conventions
Use focused commits with conventional prefixes: feat, fix, refactor, test, docs, chore, security.

## Required quality
- Add/update tests for behavior changes.
- Add authorization tests for privileged actions.
- Review migration rollback safety.
- Run formatting, static analysis, frontend checks, and production build.
- Update architecture decision records when a lasting design decision changes.

## Security
Never add secrets, .env files, customer data, private signing keys, payment credentials, or product binaries to this repository.
