# Decision Log

Record decisions that future agents must understand.

| ID | Date | Decision | Reason | Consequence |
| --- | --- | --- | --- | --- |
| D-001 | YYYY-MM-DD | Use one stable integration branch and one task branch per agent. | AI chats coordinate better with isolated branches and manager-owned integration. | All work must be assigned in `TASK_BOARD.md` and listed in `BRANCH_REGISTER.md`. |
| D-002 | YYYY-MM-DD | Use `.ai-team/` as the durable team room. | Chat memory is not a reliable shared project state. | Agents must update files before stopping. |

## Decision Rules

Log decisions when they affect:

- architecture;
- data model;
- safety;
- project process;
- release criteria;
- user-visible behavior;
- long-term maintenance.

