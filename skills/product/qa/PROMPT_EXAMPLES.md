# Prompt Examples

Use these as human-readable examples of requests that should trigger the `qa` skill.

## Example Prompts

- Start a QA session.
- I want to report some bugs and turn them into issues.
- Let’s do bug triage conversationally.
- Help me file issues from the problems I found.
- I’m testing the app and I’ll describe failures one by one.
- Run a QA session and draft durable issue reports.
- I found a few bugs. Can you turn them into GitHub issues?

## Expected Workflow

Requests using this skill should usually lead to:

- Short clarification of each reported problem
- Background exploration of the relevant codebase area for domain language and feature intent
- A decision on whether the report is one issue or should be broken into multiple issues
- Durable issue bodies written from the user perspective
- A prompt to continue with the next issue or stop
