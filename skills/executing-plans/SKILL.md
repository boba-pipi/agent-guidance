---
name: executing-plans
description: Carry out or resume an existing multi-step implementation plan in the current session. Use when the user asks to execute a plan or continue from a handoff.
---

# Executing Plans

Read the plan, its acceptance criteria and applicable project instructions. Locate the working checkout and inspect its current changes. On resume, compare the last checkpoint with actual files, tests and commits before deciding where to restart. A plan may be supplied in chat or in a file.

- Take the next task whose prerequisites hold. Implement through the normal entry point, run its acceptance check, and compare the observed output with the expectation. Use test-first cycles when requested or required by the project.
- When a check fails, distinguish an implementation defect from a stale assumption in the plan. Verify the cause. Adjust a routine implementation detail within scope and record why. Ask when the decision would change the requested behavior, scope or authorization. Continue independent work where possible.
- After each verified task, record its outcome, the check and result, relevant files or existing commit, and the next incomplete step. Use the existing task tracker or requested plan file. For a chat-only plan, keep a compact checkpoint in the conversation that can be pasted into another session. Record partial work as partial.
- Continue through the authorized tasks. If interrupted, include the working directory, outstanding changes and the exact next check in the handoff.

At completion, compare the full diff with the original request, verify the affected caller and run required project checks. Use the project's review workflow when applicable. Report observed results and remaining gaps. Follow the user's existing instructions for commits, delegation and publication.

Adapted from [Superpowers executing-plans](https://github.com/obra/superpowers/blob/main/skills/executing-plans/SKILL.md).
