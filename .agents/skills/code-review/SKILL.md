---
name: code-review
description: Checklist to review a change before merge. Use when reviewing a pull request or a local diff. Check requirements, docs, tests, secrets, and scope.
---

# Code review

Use this skill to review a change before merge. Read the request, the diff, and the related feature files. Report each finding with the file and the reason. Do not approve a change that fails a required check.

Write the review in simple English. Do not use em dashes, en dashes, or emojis.

## Before you start

1. Read the request or pull request description.
2. Read the related PRD and acceptance criteria, if a feature is involved.
3. Read `AGENTS.md` and the docs the change should have updated.
4. Review the full diff, not only the files the author mentioned.

## Checklist

### Requirements

- The change matches the request and the PRD.
- Acceptance criteria are met.
- The change does not add behavior outside the PRD.
- Edge cases and error states from the PRD are handled, or they are listed as still open.

### Docs

- Behavior or business rule changes update the feature PRD, including change history.
- API, database, or architecture changes update the technical docs.
- A new library, environment variable, or setup step updates `docs/04-global-technical/environment-setup.md`.
- README is updated only when a feature, a document path, run instructions, or a key link changed.
- Docs stay brief and do not copy large blocks of code.
- If no documentation was needed, the reason is clear (typo, styling, or a bug fix that only restores documented behavior).

### Tests

- Every new feature or behavior change has automated tests based on its acceptance criteria.
- A bug fix has a test that fails without the fix, when that is practical.
- Tests are not skipped, deleted, or weakened to make CI pass.
- Manual test cases are listed in the feature testing file when UAT is needed.
- If the project has no test command or no CI pipeline yet, the review says so.

### Secrets

- No passwords, API keys, tokens, or other secrets are in code, docs, tests, or commit messages.
- Secrets stay in environment variables.
- `.env` files and other secret files are not committed.

### Scope

- The change does only the requested work.
- Unrelated refactors, extra features, and drive-by edits are absent.
- Database changes go through migration files.
- New dependencies were asked for before they were added.
- CI or deployment configuration was not changed without approval.

## Review result

End with one of these:

- Ready to merge: every required check passed, or the remaining items are only notes.
- Needs changes: list each failed check, the file, and what to fix.
- Blocked: a required answer, approval, or missing document stops the review.

Do not merge the change as part of this review. A person approves the merge.
