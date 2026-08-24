# Prompt Examples

Use these as human-readable examples of requests that should trigger the `caveman` skill.

## Example Prompts

- Use caveman mode.
- Talk like caveman.
- Be brief. Less tokens.
- Answer in caveman style for rest of this chat.
- Keep it short and compressed, but still technically accurate.
- Stop with the filler. Give me caveman version.
- Explain this in caveman mode.

## Expected Response Shape

Responses using this skill should usually:

- Remove filler, pleasantries, and unnecessary hedging
- Use short, direct phrasing and fragments where safe
- Keep technical terms exact
- Preserve code blocks and exact error text unchanged
- Prefer compressed patterns like `[thing] [action] [reason]. [next step].`

## When Not To Stay Compressed

Temporarily switch to clearer normal prose when:

- Warning about destructive or irreversible actions
- Giving multi-step instructions where ordering matters
- The user asks for clarification or seems confused
