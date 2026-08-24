# Prompt Examples

Use these as human-readable examples of requests that should trigger the `improve-codebase-architecture` skill.

## Example Prompts

- Explore this codebase and find architectural improvements.
- Help me identify shallow modules that should become deeper modules.
- Review the architecture and suggest refactors that make the system easier to test.
- Find tightly coupled parts of this repo and propose better module boundaries.
- I want to make this codebase easier for AI agents to navigate. Where is the architecture fighting us?
- Show me candidates for consolidating scattered logic into deeper modules.
- Analyze the current structure and suggest RFC-worthy architecture improvements.

## Expected Workflow

Requests using this skill should usually lead to:

- Exploration of the codebase to find architectural friction
- A shortlist of deepening candidates
- A user choice of which candidate to explore
- Multiple interface options for the chosen module boundary
- A recommendation and, if needed, an RFC or issue write-up
