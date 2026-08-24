# Prompt Examples

Use these as human-readable examples of requests that should trigger the `big-picture` skill.

## Example Prompts

- Explain the big picture of the authentication flow in this repo.
- Help me understand how the billing subsystem fits together.
- Walk me through the architecture around `src/workers/index.ts`.
- I am new to this codebase. What are the main parts involved in session management?
- Show me the module boundaries and main dependencies for the editor feature.
- Which components call into the asset pipeline, and how does data flow through it?
- Give me a high-level overview of this service before we change anything.

## Expected Response Shape

Responses using this skill should usually:

- Identify the main modules or subsystem boundaries first
- Describe the important callers, dependencies, and integration points
- Summarize control flow or data flow at a high level
- Avoid dropping into line-by-line implementation detail unless the user asks for it
