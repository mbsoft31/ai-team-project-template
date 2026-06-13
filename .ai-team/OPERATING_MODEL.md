# AI Team Operating Model

This document defines how to run a project with one human owner, one AI manager chat, and multiple AI developer chats.

## Why This Exists

Traditional teams coordinate through meetings, issue trackers, pull requests, and shared memory. AI chats do not share reliable memory by default, so the project needs durable written state.

This template uses files as the team room:

- tasks are tracked in `.ai-team/TASK_BOARD.md`;
- branches are tracked in `.ai-team/BRANCH_REGISTER.md`;
- decisions are tracked in `.ai-team/DECISION_LOG.md`;
- finished work is handed off with `.ai-team/HANDOFF_TEMPLATE.md`;
- review and merge state is tracked in `.ai-team/INTEGRATION_QUEUE.md`.

## Roles

### Human Owner

The human owner decides:

- product or research direction;
- priorities;
- acceptable tradeoffs;
- whether to ship, pause, or change scope.

### Manager / Tech Lead Chat

The manager chat owns:

- breaking work into tasks;
- assigning work to developer chats;
- maintaining `.ai-team/`;
- reviewing branches;
- merging work;
- resolving conflicts;
- teaching the owner what process is being used and why.

### Developer Chats

Developer chats own:

- one task;
- one branch;
- implementation;
- tests or validation;
- final handoff.

Developer chats should not take new tasks without manager assignment.

## Default Team Shape

Use this shape for most projects:

| Role | Typical Scope |
| --- | --- |
| Manager | Planning, review, integration, project docs. |
| Backend A | Data model, persistence, services, imports, APIs. |
| Backend B | Business logic, safety, exports, integrations, tests. |
| UI Dev | Screens, components, design system, visual QA. |

Rename roles as needed. For example, a machine learning project may use `ML Dev`, `Data Dev`, and `UI Dev`.

## Branch Strategy

Keep the default branch stable:

```text
main
```

or:

```text
master
```

Use task branches:

```text
cdx/manager/<short-topic>
cdx/backend-a/<task-id-short-slug>
cdx/backend-b/<task-id-short-slug>
cdx/ui/<task-id-short-slug>
cdx/research/<task-id-short-slug>
```

Examples:

```text
cdx/backend-a/nsd-be-a-001-import-review
cdx/backend-b/nsd-be-b-001-dedupe-decisions
cdx/ui/nsd-ui-001-shared-styles
```

## Worktrees

Use Git worktrees when several AI chats work at once. Each chat gets its own folder and branch.

Example:

```powershell
git worktree add ..\PROJECT-backend-a -b cdx/backend-a/task-id-short-slug main
git worktree add ..\PROJECT-backend-b -b cdx/backend-b/task-id-short-slug main
git worktree add ..\PROJECT-ui -b cdx/ui/task-id-short-slug main
```

Replace `main` with `master` if needed.

## Task Lifecycle

1. Manager writes or updates a task in `TASK_BOARD.md`.
2. Manager assigns an owner and branch.
3. Developer chat starts from `START_PROMPTS.md`.
4. Developer changes task status to `Active`.
5. Developer works only inside its branch.
6. Developer runs relevant validation.
7. Developer writes a handoff and changes task status to `Review`.
8. Manager reviews the diff, checks validation, and merges or returns feedback.
9. Manager changes task status to `Done` and assigns follow-up work if needed.

## Definition Of Ready

A task is ready when it has:

- a task id;
- one owner;
- one branch name;
- concrete scope;
- acceptance criteria;
- validation expectation;
- known dependencies.

## Definition Of Done

A task is done when:

- intended files are changed;
- relevant tests or checks pass, or failures are explained;
- docs are updated if behavior changed;
- handoff is written;
- manager review is complete;
- branch is merged or accepted.

## Communication Rules

- Manager announcements go in `MANAGER_ROOM.md`.
- Architectural decisions go in `DECISION_LOG.md`.
- Branch readiness goes in `INTEGRATION_QUEUE.md`.
- End-of-work summaries use `HANDOFF_TEMPLATE.md`.
- Long discussions should end with a short file update.

## Manager Review Checklist

Before merging, the manager checks:

- branch matches the task;
- unrelated files were not changed;
- task acceptance criteria are satisfied;
- tests or validation are credible;
- docs are updated where needed;
- decisions are logged where needed;
- no secrets or local-only paths leaked unintentionally;
- final state is buildable or failure is documented.

## AI-Specific Rules

- Prefer smaller tasks than you would give a human developer.
- Keep branch ownership explicit.
- Do not assume another chat saw a message unless it is written in `.ai-team/`.
- Use handoffs as the source of truth for completed work.
- Avoid two chats editing the same files at the same time unless the manager explicitly sequences the work.

