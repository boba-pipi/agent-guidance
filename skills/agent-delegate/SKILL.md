---
name: agent-delegate
description: Use the other local agent for an independent review, test result analysis, or a scoped implementation. Routes Codex to Claude Code and Claude Code to Codex. Use when the user requests cross-agent work or quality-review calls for a second opinion.
---

# Agent Delegate

Delegate one bounded task. Pass `-From codex` in Codex and `-From claude` in Claude Code. A child completes its assigned task directly. Keep integration and the final verdict with the calling agent. Respect repository source-sharing rules, including the destination model provider. Honor requests to use only the current agent.

## Choose the mode

- **Review.** Prepare a small UTF-8 packet outside the project with the expected behavior, review criteria, source or diff with line numbers, relevant callers and observed results. Include relevant staged, unstaged and untracked work. Omit secrets, unrelated files and earlier verdicts. Claude Code can also read approved files in `-ReviewDirectory`. The launcher gives both agents the same adversarial criteria and read-only evidence. Confirm or disprove each finding on the original project. Report scope, model and effort. Use at most one follow-up within the calling workflow's budget.
- **Test.** Supply the exact executable and arguments as `-TestCommandJson`, a JSON array of strings. The launcher runs that command with normal host permissions inside a detached snapshot. Use an existing trusted test command. It records the exit code and streams and sends the other agent a bounded log excerpt to interpret. The launcher flags tracked changes and new non-ignored files in the snapshot. Apply `test-design` when designing or changing tests.
- **Code.** Describe the behavior, allowed paths, acceptance checks and pertinent project rules. The agent edits a detached snapshot. Claude Code uses scoped file tools. Codex can run focused checks in its workspace-write sandbox, and the launcher records those commands and their exit codes. Inspect the returned diff, including added files, and verify it before integration. The calling agent retains control of integration, commits and pushes.

## Run the launcher

Use PowerShell 7.4 or later. Set `$runner` to the absolute path of `scripts/invoke-delegate.ps1` in this skill and `$hostAgent` to the current host's name.

Choose effort for the particular assignment before invoking the launcher, including for review. An explicit user choice takes precedence.

| Assignment | Effort |
| --- | --- |
| Interpret a clear test log or check one mechanical edit | `low` |
| Implement a bounded change or review a familiar component | `medium` |
| Reason across modules, diagnose ambiguous failures or verify compatibility | `high` |
| Investigate subtle concurrency, data loss or a difficult disputed finding | `xhigh`, or `max` when the additional reasoning is justified and supported |

Use the receiving CLI's recommended model for the assignment. Codex defaults to the first visible model by catalog priority that supports the chosen effort. When the catalog recommends a specialist model for the task, pass its exact slug with `-Model`. Claude Code uses the model configured for the active provider. Direct Anthropic can resolve its native `default` when no model is pinned. Compatible gateways and cloud providers need a model ID for that route. Preserve the user's model selection and provider boundaries.

```powershell
& $runner -From $hostAgent -InspectRoute -Effort high
& $runner -From $hostAgent -Mode review -Effort high -PromptPath $packet
& $runner -From $hostAgent -Mode test -Effort low -PromptPath $packet -Repository $repo -TestCommandJson '["go","test","./..."]'
& $runner -From $hostAgent -Mode code -Effort medium -PromptPath $packet -Repository $repo -Revision HEAD
```

The test and code modes take one committed revision, defaulting to `HEAD`, and return JSON with the revision, snapshot path and agent summary. Use the named revision's actual contents when scoping the task. Snapshots remain available for inspection and later cleanup. Repos requiring submodules or dependencies may need a project-specific test command to set them up.

Pass the chosen `-Effort` on each call. For manual invocations that omit it, the launcher honors a supported Claude effort setting and otherwise uses `medium`. Report the model and requested effort with the result. Report authentication, model or sandbox failures using the recorded evidence.

## Progress and cancellation

Wait for the CLI to finish or for the user to cancel. A quiet period only changes the progress report. Keep the calling session waiting when its command tool returns a session ID. Use its next status check to continue monitoring the same invocation.

Claude Code uses streaming JSON with partial messages. The launcher prints a startup notice and a progress summary every 30 seconds on the information stream, keeping structured results on the success stream. Progress includes elapsed time, current status, event count, the last event type or tool name, and the diagnostic path. A `draining` status means the direct child exited and its output pipes are still open.

Use Ctrl+C in a terminal to cancel. Windows uses a Job Object to clean up assigned processes when the direct child exits or the run is cancelled. Assignment happens immediately after launch. A program that spawns children before assignment needs atomic process creation for complete ownership. On other platforms, cancellation terminates the process tree while the direct child is alive.

Each invocation keeps local diagnostics in a private temporary directory outside the evidence or checkout. `*.status.json` records elapsed time, first and last output, last event, exit status, and whether a final result arrived. The stdout and stderr logs survive failures and redact known credential and configured endpoint values. They may contain task content. Respect project disclosure rules when inspecting or sharing them.

When an invocation fails, inspect the status and redacted error log. Report the observed condition and diagnostic path. The calling workflow decides whether to retry with the existing provider and model.
