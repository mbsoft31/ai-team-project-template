# AGENTS.md - Project Coding Rules

These instructions apply to every AI coding agent working in this repository.

## Project North Star

Replace this section with the product or research goal. Keep it short enough that an agent can remember it while making implementation decisions.

## Current Task Boundary

Agents must work only on the task assigned in `.ai-team/TASK_BOARD.md`.

Do not expand scope without leaving a note for the manager in `.ai-team/MANAGER_ROOM.md` or in the task handoff.

## Required Reading

Before coding, every agent must read:

1. `AGENTS.md`
2. `.ai-team/README.md`
3. `.ai-team/OPERATING_MODEL.md`
4. `.ai-team/TASK_BOARD.md`
5. `.ai-team/BRANCH_REGISTER.md`
6. `.ai-team/MANAGER_ROOM.md`

## Team Operating Rules

- One task per branch.
- One owner per branch.
- Do not work directly on `main` or `master` unless the manager assigns integration work.
- Keep task status current in `.ai-team/TASK_BOARD.md`.
- Keep branch status current in `.ai-team/BRANCH_REGISTER.md`.
- If a task changes architecture, product behavior, safety posture, or process, update `.ai-team/DECISION_LOG.md`.
- Before stopping work, leave a handoff using `.ai-team/HANDOFF_TEMPLATE.md`.
- Manager owns review, merge, and conflict resolution.

## Engineering Principles

Replace or extend these for the project:

- Prefer boring, maintainable code.
- Keep domain logic separate from UI.
- Add tests proportional to risk and blast radius.
- Prefer deterministic fixtures.
- Do not introduce new languages, frameworks, background services, or cloud dependencies unless assigned.
- Do not hide failing checks.

## Safety Rules

Replace or extend these for the project:

- No destructive operations without explicit manager or owner approval.
- No secrets in code, logs, issues, prompts, or handoffs.
- No real network calls in tests unless the task explicitly allows them.
- No uploading local files unless the task explicitly allows it.
- No hidden background agents or watchers.

## Done Means

Each task should update:

- implementation files;
- relevant tests or validation artifacts;
- documentation if behavior changes;
- `.ai-team/TASK_BOARD.md` task status;
- `.ai-team/BRANCH_REGISTER.md` branch status;
- `.ai-team/INTEGRATION_QUEUE.md` when ready for review.

