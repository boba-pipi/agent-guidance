---
name: writing-plans
description: Turn settled requirements into an implementation plan that another engineer or agent can execute. Use when asked to plan a multi-step change or prepare an implementation handoff.
---

# Writing Plans

Start at the actual entry point. Read the relevant callers, existing tests and project instructions. State the observable outcome, constraints and decisions already made. Resolve details the repository answers. Ask about an open decision when its answer changes the behavior or scope.

Split the work at independently verifiable behavior changes. Put setup, migrations and wiring with the task that needs them. Order tasks by dependency and keep each task understandable to a reader who missed the design conversation.

For each task, give the reader:

- The result a caller or user should observe.
- The files and symbols to change, the interface consumed or produced, and any compatibility requirement. Distinguish proposed files from existing ones.
- The concrete implementation steps and the prerequisite supplied by an earlier task.
- The verification command or manual action and what result demonstrates success. Mark a command as proposed if it has not been run.

Read the plan once as its implementer. Check that every requested outcome has an owner and an acceptance check, and that adjoining tasks agree on interface names, values and failure behavior. Reuse existing checks where they already cover the risk.

Deliver the plan in chat by default. Save it at the requested location when a file is wanted. A request for a plan ends with the plan. Implementation can continue in the same session when the user has also requested execution.

Adapted from [Superpowers writing-plans](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md).
