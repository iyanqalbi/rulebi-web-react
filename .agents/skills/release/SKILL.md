---
name: release
description: Steps to release a change and to write release notes. Use when preparing a release, checking a deploy, or updating docs/05-release/release-notes.md.
---

# Release

Use this skill to release a change and to write release notes.

Write release notes in simple English. Do not use em dashes, en dashes, or emojis. Do not invent version numbers, dates, or links. If a fact is missing, write "not available yet".

Never push, deploy, or merge without permission.

## Files to use

- Release notes template and current notes: `docs/05-release/release-notes.md`
- Deploy steps: `docs/05-release/deployment.md`
- Feature acceptance criteria: `docs/03-features/FXX-name/prd.md` and `docs/03-features/FXX-name/testing.md`

Also read `AGENTS.md` and `docs/04-global-technical/environment-setup.md` when setup or run steps matter.

## Before release

1. Confirm the change is on a branch and has a pull request. Do not work on `main`.
2. Confirm the pull request states what changed, why, and how it was tested.
3. Run lint and tests if the project has those commands. If a command is "not available yet", say so.
4. Confirm CI passed, if the project has a CI pipeline. If there is no CI pipeline, say so. Do not set one up unless asked.
5. Review the change with the `code-review` skill: requirements, docs, tests, secrets, and scope.
6. Confirm a person approved the pull request. Merge through a pull request only after CI passes and a person approves.
7. Confirm deploy permission. Do not deploy without it.

## Write release notes

Open `docs/05-release/release-notes.md`. Update the existing sections. Do not create a second release notes file.

Fill these sections:

- Version: the version or tag for this release. If none exists, write "not available yet".
- Summary: what this release is for, in one or two sentences.
- Changes: the user-facing and important technical changes. Group them in a short list.
- Known issues: problems that remain. Write "none" if there are none.
- Upgrade notes: steps a user or operator must take. Write "none" if there are none.

Rules for the notes:

- Mention only changes that are in this release.
- Do not copy the PRD or the full diff.
- Do not include secrets.
- If docs, setup, or a breaking change needs a user action, put that action in Upgrade notes.

## Deploy

1. Read `docs/05-release/deployment.md`.
2. Check Environments, Prerequisites, Steps, Verify, and Rollback.
3. If a section is still a heading with no detail, write "not available yet" in your report. Do not invent a deploy process.
4. After deploy, follow the Verify section. If verification fails, follow Rollback if those steps exist, and report what happened.
5. Record the release in the notes only after the release is real. Do not mark a version as released before it is.

## Checks before finishing

- `docs/05-release/release-notes.md` has Version, Summary, Changes, Known issues, and Upgrade notes for this release.
- Deploy permission was confirmed, or deploy was not done.
- Tests and CI status are reported, including anything that could not be run.
- No secrets appear in the notes or in the report.
