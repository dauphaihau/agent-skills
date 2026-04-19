---
name: prd
description: Turn the current conversation into a structured Product Requirements Document. Use when the user wants to document a feature, create a spec, write a PRD, or capture requirements from a discussion.
---
# PRD Writer


Synthesize the current conversation into a structured PRD without interviewing the user — just extract what's already been discussed and make the gaps explicit.

## Process

### 1. Extract from context

Read the conversation and identify:
- The problem being solved
- Who it's for (users, roles, personas)
- What success looks like
- Technical constraints already mentioned
- What's explicitly out of scope

### 2. Draft the PRD

Use the template below. For any section where the conversation didn't provide information, write `[TBD]` — never invent requirements.

### 3. Present and confirm

Show the draft to the user. Ask only:
> "Anything missing, wrong, or that should be marked TBD?"

Don't run a full interview. If context is thin, produce a thin PRD — that's honest.

## PRD Template

```markdown
# [Feature Name]

## Problem

[1–2 sentences. What breaks, what's missing, what pain exists today?]

## Goal

[One sentence. What does success look like when this ships?]

## Users

[Who uses this? What do they need to do?]

## Requirements

### Must have (P0)
- [ ] ...

### Should have (P1)
- [ ] ...

### Won't have (this version)
- ...

## User flows

[Step-by-step for the primary scenario. Use numbered lists.]

1. User does X
2. System responds with Y
3. User sees Z

## Edge cases

- What happens when [failure scenario]?
- What if [unusual input]?

## Open questions

- [ ] [Decision not yet made]

## Out of scope

- [Explicitly excluded things]

## Acceptance criteria

- [ ] Given [context], when [action], then [outcome]
```

## Tone

- Precise, not exhaustive. A PRD that says the right things in 1 page beats one that hedges everything in 5.
- Requirements are verifiable. "Fast" is not a requirement. "p95 < 200ms" is.
- Use checkboxes for must-haves and acceptance criteria so the list can become a tracking artifact.
