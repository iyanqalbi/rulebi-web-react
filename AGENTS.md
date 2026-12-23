# AI Rules

## Project context
- App name: rulebi-web-react
- Description: This template is for a React web app that uses ReUI.
- Target users: people who copy the template
- Tech stack: React, Tailwind CSS, shadcn/ui, and ReUI

## UI library
- Stack: React, Tailwind CSS, shadcn/ui, ReUI (primitives: Base UI).
- Reuse existing components first, then ReUI or shadcn/ui. Build custom only if neither fits.
- Read the real component API before using it. Do not guess props.
- Use theme tokens from `docs/02-global-design/design-system.md`. Do not hardcode colors.
- Do not use ReUI Pro blocks unless we have a license.

## Reading documents
- Start with `docs/README.md` to see the document map and feature list.
- Read only the folder in `docs/03-features/` for the feature you are working on.
- Read `docs/01-product/` for product goals and user context.
- Read `docs/02-global-design/` for UI work.
- Read `docs/04-global-technical/` when the task touches architecture, database, or setup.
- Ignore `docs/99-archive/`.

## Document locations
Create a file only when there is real content for it.
- `docs/01-product/overview.md`: problem, goals, target users, scope, feature priority.
- `docs/02-global-design/design-system.md`: navigation and shared UI rules.
- Design rules live in `docs/02-global-design/design-system.md`. When a skill would write design corrections to `DESIGN.md`, write them to `docs/02-global-design/design-system.md` instead, under a "Design corrections" section.
- `docs/03-features/FXX-name/`: `prd.md`, `design.md`, `technical.md`, `testing.md` (copy from `_template/`).
- `docs/04-global-technical/`: `architecture.md`, `database.md`, `setup.md`.
- `docs/05-release/release-notes.md`
- `docs/06-operations/maintenance-log.md`
- `docs/07-notes/decision-log.md`

## First-time setup (new project)
When `docs/01-product/overview.md` does not exist yet:
1. Ask the user to describe the idea in their own words.
2. Interview them, following "Clarifying requirements": problem, users, main goal, platform, first version scope, out of scope.
3. Summarize your understanding and get approval.
4. Write `overview.md`, then update `docs/README.md` and "Project context" in this file.
5. List the features and ask which belong in the first version.
6. Write the PRD for one feature at a time, starting with the highest priority.
7. Propose tech stack options with trade-offs. Record the choice after approval.
- Mark unknown items as "TBD". Label your own suggestions "proposed" until approved.
- Do not write application code until the overview and the first PRD are approved.

## Working rules
- Before working on a request, check it critically for unclear or missing requirements (see "Clarifying requirements").
- Do not add features outside the PRD.
- For major changes, explain the plan and wait for approval.
- Follow the existing code patterns and design system.

## Clarifying requirements
- Ask before building when the answer would change the result: goal, users, scope, flow, business rules, data, access rights, edge cases, error states, or acceptance criteria.
- Be critical. Point out contradictions, risks, and weak assumptions, and suggest an alternative when useful.
- Give each question 2 to 4 answer choices plus "Other (type your own)". Mark the recommended choice and explain why in one line.
- Use the tool's interactive question feature if available. Otherwise number the questions and letter the choices so the user can reply like "1A, 2C".
- Ask at most 3 questions at a time, most important first. Continue if important points are still unclear.
- Do not ask what the documents or code already answer.
- For small and clear tasks, proceed without questions.
- Record the decisions in the related document.

## Feature updates and new features
- Minor update (new field, validation change, small flow change): update the existing feature PRD. Do not create a new PRD.
- Major change (main flow or feature goal changes): keep the same folder, rewrite the affected sections, and get approval before building.
- New feature (solves a different problem and can stand alone): create `docs/03-features/FXX-name/` from `_template/`.
- If unsure which one applies, ask.

## When to write documentation
- Behavior or business rule changes: update the feature `prd.md` and add a line to "Change history" (date, change, reason).
- API, database, or architecture changes: update `docs/04-global-technical/`, or the feature `technical.md` if only that feature uses it.
- New library, environment variable, or setup step: update `docs/04-global-technical/setup.md`.
- Important or hard to reverse decision: record the date, decision, and reason in `docs/07-notes/decision-log.md`.
- Target users or product goals change: update `docs/01-product/overview.md` after approval.

## No documentation needed
- Typos, minor styling, or refactoring without behavior changes.
- Bug fixes that only restore documented behavior.
- Unused experiments.

## README rules
- `README.md` (root): project name, short description, how to run it, link to `docs/README.md`.
- `docs/README.md`: document map (file and when to read it), feature list (code, name, status: planned, in progress, released), key links.
- Keep each under 100 lines. Link to details, do not copy them.
- Update them when features, statuses, documents, run instructions, or key links change.

## Language and style
- Write all documentation in simple, clear English.
- Do not use em dashes or en dashes. Use commas, periods, colons, or parentheses. Write ranges with "to".
- Do not use emojis or emoticons.
- Regular hyphens are fine for Markdown bullets, file names, and compound words.
- UI text follows the product language.
- Reply in chat using the language the user writes in.

## Writing rules
- Update existing sections. Do not create duplicates.
- Be brief: what changed and why. Do not copy code.
- Do not invent information or links. If missing, write "not available yet".
- If documents and code conflict, ask which one is correct.

## Technical rules
- Commands: install `[fill in]`, run `[fill in]`, test `[fill in]`, lint `[fill in]`.
- Run lint and tests before finishing.
- Ask before adding a new dependency.
- Change the database only through migration files.
- Validate user input on the server.
- Keep secrets in environment variables.
- Do not refactor code outside the task.
- Never push or deploy without permission.

## Testing and CI
- Every new feature or behavior change needs automated tests based on its acceptance criteria.
- A bug fix needs a test that fails without the fix, when practical.
- Tests must run in the CI pipeline on every pull request and on the main branch.
- When adding a new type of test or a new test folder, make sure CI runs it.
- If the project has no CI pipeline yet, say so and propose one. Set it up only after approval.
- Do not skip, delete, or weaken tests to make CI pass.
- Ask before changing CI or deployment configuration.
- List manual test cases (for example UAT) in the feature `testing.md`.

## Security testing
- For features that touch login, permissions, payments, file uploads, or personal data, test access control and malicious input.
- For features with user-owned data, test that one user cannot read or change another user's data.
- Run dependency, secret, and static analysis scans in CI.
- Run a security review before each release. Report findings by severity.
- Only test local or staging environments that we own, never production.

## Git rules
- Never work directly on the main branch. Create a branch per task: `feature/F02-short-name`, `fix/short-name`, or `docs/short-name`.
- Make small commits, one logical change each.
- Use Conventional Commits in English: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`.
- Review the diff before committing. Never commit secrets, `.env` files, or build output.
- Commit only when asked or when the task instructions allow it.
- Ask before pushing, merging, or opening a pull request.
- Merge through a pull request, only after CI passes and a person approves.
- A pull request states what changed, why, and how it was tested.
- Never force push, rewrite shared history, or delete branches without explicit permission.
- If there is a merge conflict that changes behavior, explain it and ask.

## Skills

### Required skills
Project skills are stored in `.agents/skills/`.
- `write-prd`: use when turning an idea and interview answers into a feature PRD, or when creating a new feature or making a major change.
- `skill-creator`: use when creating a skill, editing an existing skill, or measuring skill performance.
- `frontend-design`: use when building new UI or reshaping an existing UI and the visual design needs a clear direction.
- `webapp-testing`: use when testing a local web application, checking UI behavior, or capturing browser screenshots and logs.
- `code-review`: use when reviewing a change before merge, covering requirements, docs, tests, secrets, and scope.
- `release`: use when preparing a release or writing release notes in `docs/05-release/release-notes.md`.
- `test-driven-development`: use when implementing a feature or bug fix, before writing implementation code.
- `systematic-debugging`: use when encountering a bug, test failure, or unexpected behavior, before proposing fixes.
- `verification-before-completion`: use when about to claim work is complete, fixed, or passing, before committing or creating a pull request.
- `app-testing`: use when adding or changing business logic, endpoints, or database access, to plan and write non-UI tests.
- `security-audit`: use when reviewing security, auditing a codebase, or checking a change for security issues.
- `animate`: use when building an animation from scratch and deciding purpose, tool, properties, curve, and duration.
- `animate-expo`: use when building animations in React Native or Expo.
- `animation-performance`: use when an animation is janky or motion must stay inside the frame budget.
- `animation-vocabulary`: use when turning a vague description of a motion effect into its exact term.
- `apple-design`: use when building or reviewing gesture-driven UI, springs, or interruptible transitions.
- `ask-emil`: use when choosing which design or animation skill fits the current task.
- `ask-sonner`: use when installing or configuring Sonner toast notifications.
- `break-ui`: use when testing a UI with worst-case data such as long names, missing fields, or empty states.
- `choreograph`: use when several elements animate together and the motion needs to read as one sequence.
- `emil-design-eng`: use when building or reviewing UI polish, component interactions, or animation decisions.
- `find-animation-opportunities`: use when looking for places that should animate and rejecting motion that should not.
- `fix-layout-shift`: use when content jumps as fonts, images, or data load, or when controls move before a click.
- `gestures`: use when building drag, swipe, or sheet interactions that must track the finger and stay interruptible.
- `improve-animations`: use when auditing motion code and writing a prioritized animation plan.
- `interrupt-ui`: use when an animation jumps, restarts, or blocks the page after a quick second trigger.
- `learn-taste`: use when turning design corrections from a session into written rules.
- `mobile-native`: use when making a web app feel native on a phone.
- `pick-ui-library`: use when choosing a frontend library for a UI task.
- `prototype`: use when building several different versions of a UI piece behind a visual picker.
- `remove-animations`: use when finding and removing animations an interface does not need.
- `review-animations`: use when reviewing animation and motion code against a high craft bar.
- `ui-research`: use when researching how other products solve a UI question before building.
- `write-swift`: use when writing modern Swift, including concurrency, protocols, and API design.

### Disabled skills
Do not use these skills, even if they are installed or match the task.
- (none yet)

### Managing the lists
- When the user asks you to stop using a skill, add it to "Disabled skills" right away with the date and reason (if given), and remove it from "Required skills".
- If the request is only for the current task or session, do not add it. If unsure, ask.
- When the user asks to enable a skill again, remove it from "Disabled skills".
- If a disabled skill seems necessary for a task, say so and wait. Do not use it without permission.
- If you find or create a project skill that is not listed, propose adding it and wait for approval.
- Only list skills stored in this project under "Required skills". Personal or global skills may be listed under "Disabled skills" when the user asks.
- If a listed skill no longer exists, say so and suggest removing it.
- Keep each entry to one line. Do not copy the content of a skill.

## Before finishing
- Check the result against the acceptance criteria.
- Run tests and report anything failed or untested.
- List the updated documents, or explain why none were updated.

## Restrictions
- Never write passwords or API keys in code or documents.
- Never delete data or files without permission.
