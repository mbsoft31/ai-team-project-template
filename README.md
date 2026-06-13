# AI Team Project Template

A reusable project operating system for managing one human project owner, one AI manager chat, and multiple AI developer chats.

This template is not tied to any framework or programming language. It gives each project a durable "team room" in `.ai-team/`, so every chat can coordinate through files instead of relying on fragile chat memory.

## The Better Way

Do not copy one project's exact process into every new project. Use a small standard core and then add only the extra controls the project needs.

Use this model:

1. **Core workflow** for most software projects.
2. **Lightweight spike variant** for prototypes, experiments, and solo work.
3. **Evidence-gated variant** for research, regulated, safety-sensitive, financial, medical, or high-risk projects.

The core idea is simple: one stable integration branch, one task branch per AI developer, written handoffs, and manager-owned review.

## Where To Use This

Use this template at the root of a new repository.

Recommended root files:

```text
AGENTS.md
.ai-team/
README.md
src/
tests/
docs/
```

`.ai-team/` is the project room. It is where the manager and developer chats coordinate tasks, branches, decisions, handoffs, and integration.

## When To Use This

Use the **core workflow** when:

- more than one AI chat is coding;
- you want clean branches and handoffs;
- you need the manager chat to review and merge work;
- the project will live longer than a one-off script.

Use **variants/lightweight-spike** when:

- the project is a short prototype;
- one AI chat is doing most of the work;
- speed matters more than formal review;
- you still want enough notes to resume later.

Use **variants/evidence-gated** when:

- wrong output can cause real damage;
- research claims need provenance;
- a release must be auditable;
- the project handles sensitive data, money, health, legal, security, or academic evidence.

## How To Start A New Project

1. Create a new repository from this template on GitHub.
2. Clone it locally.
3. Edit `AGENTS.md` for project-specific rules.
4. Follow `.ai-team/CUSTOMIZATION_CHECKLIST.md`.
5. Fill `.ai-team/TEAM_CHARTER.md`.
6. Fill `.ai-team/TASK_BOARD.md` with the first sprint.
7. Create one branch/worktree per developer chat.
8. Start each developer chat with a prompt from `.ai-team/START_PROMPTS.md`.
9. The manager chat reviews handoffs, merges branches, updates the board, and assigns the next task.

## Standard Branch Strategy

```text
main or master
cdx/manager/<short-topic>
cdx/backend-a/<task-id-short-slug>
cdx/backend-b/<task-id-short-slug>
cdx/ui/<task-id-short-slug>
cdx/research/<task-id-short-slug>
```

Use one branch per task. Do not let two AI chats edit the same branch at the same time.

For parallel work, use Git worktrees:

```powershell
git worktree add ..\PROJECT-backend-a -b cdx/backend-a/task-id-short-slug main
git worktree add ..\PROJECT-backend-b -b cdx/backend-b/task-id-short-slug main
git worktree add ..\PROJECT-ui -b cdx/ui/task-id-short-slug main
```

If your default branch is `master`, replace `main` with `master`.

## Manager Responsibilities

The manager chat owns:

- task breakdown;
- branch ownership;
- cross-agent communication;
- review and integration;
- keeping `.ai-team/` current;
- teaching the human owner what is happening and why.

Developer chats own:

- one task at a time;
- one branch at a time;
- tests or validation for their task;
- a final handoff before stopping.

## Files

| File | Purpose |
| --- | --- |
| `AGENTS.md` | Rules every AI agent must read before coding. |
| `.ai-team/README.md` | Start-here guide for the team room. |
| `.ai-team/OPERATING_MODEL.md` | Full workflow and role model. |
| `.ai-team/TEAM_CHARTER.md` | Project-specific ownership, goals, and constraints. |
| `.ai-team/CUSTOMIZATION_CHECKLIST.md` | First-hour setup checklist for applying the template. |
| `.ai-team/TASK_BOARD.md` | Current sprint and backlog. |
| `.ai-team/BRANCH_REGISTER.md` | Branch ownership and status. |
| `.ai-team/MANAGER_ROOM.md` | Manager announcements and cross-team instructions. |
| `.ai-team/DECISION_LOG.md` | Durable decisions and rationale. |
| `.ai-team/INTEGRATION_QUEUE.md` | Branches waiting for review/merge. |
| `.ai-team/HANDOFF_TEMPLATE.md` | Required developer handoff format. |
| `.ai-team/START_PROMPTS.md` | Copy/paste prompts for new AI developer chats. |

## Install Into An Existing Repo

Copy these files into the target repo:

```text
AGENTS.md
.ai-team/
.github/
```

Then customize:

- project name in `.ai-team/TEAM_CHARTER.md`;
- roles in `.ai-team/START_PROMPTS.md`;
- branch names in `.ai-team/BRANCH_REGISTER.md`;
- first tasks in `.ai-team/TASK_BOARD.md`.

## Rule Of Thumb

If a fact affects another chat, it goes in a file. If a branch is active, it is in the branch register. If work is ready for review, it is in the integration queue. If an agent stops, it leaves a handoff.
