# Prompt Examples

Use these as human-readable examples of requests that should trigger the `tdd` skill.

## Example Prompts

- Build this feature using TDD.
- Fix this bug with a red-green-refactor workflow.
- Start with a failing test, then implement the minimum code to pass.
- I want test-first development for this change.
- Help me write one integration-style test at a time for this feature.
- Use TDD and focus on behavior through the public interface.
- Do this as tracer bullets, not by writing all tests up front.

## Expected Workflow

Requests using this skill should usually lead to:

- Agreement on the public interface and highest-priority behaviors
- One failing test for one behavior
- Minimal implementation to make that test pass
- Repeated red-green cycles for each remaining behavior
- Refactoring only after returning to green
