# Prompt Examples

Use these as human-readable examples of requests that should trigger the `prd` skill.

## Example Prompts

- Turn this discussion into a PRD.
- Write a product requirements doc from what we already discussed.
- Capture this feature conversation as a spec.
- Make a PRD for this feature without asking me a full set of follow-up questions.
- Summarize the requirements from this thread into a structured document.
- Convert this planning discussion into a one-page product spec.
- Draft the PRD and mark missing pieces as TBD.

## Expected Workflow

Requests using this skill should usually lead to:

- Extraction of requirements from the existing conversation only
- A structured PRD using the skill's template
- Explicit `[TBD]` markers where the conversation lacks details
- A short confirmation prompt asking what is missing, wrong, or should stay TBD
