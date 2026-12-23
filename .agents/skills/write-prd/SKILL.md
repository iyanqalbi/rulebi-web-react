---
name: write-prd
description: Turn an idea and interview answers into a feature PRD with a consistent format. Use when creating a new feature, making a major change, or writing docs/03-features/FXX-name/prd.md. The PRD must cover goal, users, scope, user stories, business rules, and acceptance criteria.
---

# Write a PRD

Use this skill to turn an idea and interview answers into a feature PRD.

The finished PRD must cover:

- Goal
- Users
- Scope
- User stories
- Business rules
- Acceptance criteria

Write the PRD in simple, clear English. Do not use em dashes, en dashes, or emojis. Do not invent information. If a fact is missing, write "not available yet" or put it under Open questions.

## When to use it

- A new feature: copy the template and write a new PRD.
- A major change: the main flow or the feature goal changes. Keep the same folder. Rewrite the affected PRD sections. Get approval before building.
- Do not use it for a minor update. A new field, a validation change, or a small flow change updates the existing feature files. Do not create a new PRD for that.
- If you are unsure which case applies, ask.

## Files to use

- Template: `docs/03-features/_template/prd.md`
- New or updated PRD: `docs/03-features/FXX-name/prd.md`

Also read, when they exist:

- `AGENTS.md`
- `docs/01-product/` for product goals and users
- The other files in `docs/03-features/_template/` if the change needs design, technical, or testing notes
- The existing feature folder if this is a major change

Ignore `docs/99-archive/`.

## Steps

1. Collect the idea and the interview answers. Read the documents and code first. Do not ask what they already answer.
2. If a missing answer would change the result, ask before writing. Cover goal, users, scope, flow, business rules, data, access rights, edge cases, error states, and acceptance criteria.
3. Ask at most 3 questions at a time, most important first. Give each question 2 to 4 answer choices plus "Other (type your own)". Mark the recommended choice and explain why in one line. Point out contradictions, risks, and weak assumptions.
4. For a new feature, copy `docs/03-features/_template/` to `docs/03-features/FXX-name/`. Use the next free feature number and a short name.
5. Write `docs/03-features/FXX-name/prd.md`. Start from the template headings. Add any heading needed so the PRD covers goal, users, scope, user stories, business rules, and acceptance criteria.
6. Record the interview decisions in the PRD. Leave unanswered items under Open questions.
7. Add a change history line with the date, the change, and the reason.
8. If the product goals or target users change, update `docs/01-product/` only after approval.
9. Check the PRD against the list below before you finish.

## PRD format

Use this structure. Keep headings that the template already has. Add the required headings if the template does not have them.

```markdown
# Feature PRD

## Summary

## Goal

## Users

## Scope

## Out of scope

## User stories

## Business rules

## Requirements

## Acceptance criteria

## Open questions

## Change history
```

### What each section should contain

- Summary: one or two sentences on what the feature does.
- Goal: the problem this feature solves and the result users should get.
- Users: who uses it, and any role or access difference.
- Scope: what is included in this feature.
- Out of scope: what this feature will not do.
- User stories: one story per user goal, in the form "As a [user], I want [action], so that [benefit]."
- Business rules: the rules the product must follow, including validation, limits, and who may do what.
- Requirements: the behavior the product must provide. Keep this aligned with the user stories and business rules.
- Acceptance criteria: checkable results. Each item should be testable.
- Open questions: items that are still unknown. Do not guess the answer.
- Change history: date, change, and reason.

## Checks before finishing

- The PRD is at `docs/03-features/FXX-name/prd.md`.
- Goal, users, scope, user stories, business rules, and acceptance criteria are present and filled from the idea and interview answers.
- Out of scope is explicit.
- No invented names, numbers, or links.
- Language is simple English, with no em dashes, en dashes, or emojis.
- Change history has a new line for this write or rewrite.
