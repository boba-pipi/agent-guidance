---
name: tdd
description: Implement a feature or fix one behavior at a time using red-green-refactor when the user asks for TDD, test-first development, or the project requires it.
---

# Test-Driven Development

Use the project's test runner and the closest public interface that exposes the requested behavior. Select cases by risk with `test-design` when available.

1. **Red.** Pick one observable example. State the expected result, write the smallest test that asserts it, and run that test against the current implementation. Read the failure. A broken fixture, unrelated error or test that never ran provides no evidence about the behavior. Repair the setup and repeat. If the test already passes, check whether the requirement is already met or choose the missing case.
2. **Green.** Make the smallest production change that satisfies the example. Rerun the same test and the affected existing checks. Investigate regressions before extending the change.
3. **Refactor.** With the checks green, simplify the touched code where useful. Rerun the checks after each material refactor. Start the next behavior with a fresh red example.

For a fix, the red assertion should reproduce the reported failure through its normal entry point. If a fix is already present, preserve existing work and use an isolated known-bad revision when practical to establish that the test detects the bug. Report the red failure observed, the green result and any check you could not run.

Adapted from [Superpowers test-driven-development](https://github.com/obra/superpowers/blob/main/skills/test-driven-development/SKILL.md).
