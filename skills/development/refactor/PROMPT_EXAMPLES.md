# Prompt Examples

Use these as human-readable examples of requests that should trigger the `refactor` skill.

## Example Prompts

- Help me refactor this module safely.
- Clean up this code without changing behavior.
- This implementation works, but it is too hard to read and test.
- I want to extract better structure from this class.
- Can you reduce complexity here without adding features?
- Refactor this service into smaller pieces.
- Improve this code path, but keep behavior identical.

## Expected Workflow

Requests using this skill should usually lead to:

- A safety check for tests or characterization tests first
- Clarification of the structural goal and what is out of scope
- A micro-step refactor plan with tests staying green throughout
- Structural changes only, without mixing in bug fixes or feature work
- Small stable checkpoints or commits when appropriate
