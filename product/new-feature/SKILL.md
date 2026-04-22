---
name: new-feature
description: Plan and implement a new feature end-to-end — interface design, tests, implementation, integration. Use when the user wants to add a new feature, build something new, or says "I need to add X".
---

# New Feature

## Philosophy

Understand before building. A feature built on wrong assumptions costs more to fix than the time saved by starting immediately.

## Process

### 1. Clarify scope (5 minutes)

Before touching the codebase, ask the user:
- What problem does this solve for the user?
- What does the happy path look like? (walk through it step by step)
- What does success look like when this ships?
- What's explicitly out of scope for this version?

Stop here if answers are unclear — a foggy spec produces foggy code.

### 2. Explore the codebase

Understand the terrain:
- Where does similar functionality live?
- What patterns does the codebase already use? (don't introduce a new one without reason)
- What existing code will this touch or extend?
- Are there tests for the areas being changed?

### 3. Propose the interface

Show the user the public-facing interface before implementing:
- Function signatures, component props, API endpoints, CLI flags
- This is the cheapest moment to change direction

Get explicit approval before proceeding.

### 4. Write tests first (if codebase has tests)

Following [TDD](../tdd/SKILL.md):
- Write tests for the behavior, not the implementation
- Start with the happy path, then edge cases
- Tests must fail before implementation begins

### 5. Implement

- One logical chunk at a time
- Stay strictly within the agreed scope
- Reuse existing patterns — don't introduce new abstractions unless necessary
- Run tests after each meaningful unit of work

### 6. Integration and cleanup

- [ ] Feature works end-to-end in the actual app (not just in tests)
- [ ] No dead code or debug artifacts left behind
- [ ] Types are correct (no `any`, no casts without justification)
- [ ] New code follows existing file/module conventions

### 7. Review checklist

```
[ ] Happy path works
[ ] Edge cases handled (empty state, errors, loading)
[ ] No regressions in existing functionality
[ ] Tests pass
[ ] Types compile cleanly
[ ] No console.logs or debug code
[ ] PR description explains the why, not just the what
```

## Scope discipline

If you discover related improvements while implementing:
- Note them, but don't implement them now
- Suggest a follow-up task or issue
- Keep the current change focused on the original ask

An unfocused PR is hard to review, hard to revert, and hard to bisect.
