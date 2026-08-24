# Prompt Examples

Use these as human-readable examples of requests that should trigger the `domain-model` skill.

## Example Prompts

- Stress-test this feature plan against our domain model.
- Challenge my design and make sure the terminology is correct.
- Help me clarify the language for this workflow before we implement it.
- Interview me about this proposal and update the domain docs as we resolve terms.
- I want to make sure our glossary and architecture decisions are explicit before coding.
- Walk through this design one decision at a time and call out fuzzy terms.
- Compare this plan against the existing code and domain language.

## Expected Workflow

Requests using this skill should usually lead to:

- One question at a time, with a recommended answer
- Checks against existing `CONTEXT.md`, `CONTEXT-MAP.md`, ADRs, and code
- Immediate callouts when terms conflict with the current glossary
- Inline `CONTEXT.md` updates as terms are resolved
- ADR suggestions only for hard-to-reverse, surprising, trade-off decisions
