# Lightweight Spike Variant

Use this variant for small experiments, weekend prototypes, proof-of-concept branches, or solo AI coding sessions.

## When To Use

Use this when:

- the project may be thrown away;
- one AI chat is doing most implementation;
- you need speed more than formal review;
- the cost of a mistake is low;
- there is no external release yet.

## How It Differs From Core

- One manager chat may also do implementation.
- One task branch can contain a full spike.
- Handoffs are shorter.
- Decision logging is limited to choices that affect future work.
- Integration queue is optional unless more than one branch exists.

## Minimal Files To Keep

```text
AGENTS.md
.ai-team/README.md
.ai-team/TASK_BOARD.md
.ai-team/DECISION_LOG.md
.ai-team/HANDOFF_TEMPLATE.md
```

## Task Board Shape

Use fewer columns:

```markdown
| Task ID | Status | Scope | Done Means |
| --- | --- | --- | --- |
| SPIKE-001 | Active | Build the smallest useful prototype. | Runs locally and known gaps are listed. |
```

## Stop Rule

When the spike starts producing reusable product code, switch back to the core workflow before adding more developer chats.

