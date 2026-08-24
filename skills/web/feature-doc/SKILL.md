---
name: feature-doc
description: Write Markdown documentation for a web feature, including purpose, scope, user flow, UI states, edge cases, acceptance criteria, and implementation notes. Use when the user wants a feature doc, web spec, handoff note, or scoped documentation for a page, flow, or component.
---

# Feature Doc

Use this skill when the user asks for:
- a Markdown document for a web feature
- scoped documentation for a page, flow, or component
- a handoff doc for design, frontend, QA, or product
- feature behavior, states, and acceptance criteria written down clearly

## Goal

Turn a web feature description into a concise, reviewable Markdown document.
Make scope, behavior, UI states, and open questions explicit without inventing missing facts.

## Workflow

1. Identify the feature boundary:
   - page, flow, component, or interaction
   - target user and primary task
   - what is in scope vs out of scope
2. Capture the user-visible behavior:
   - entry points
   - main flow
   - primary actions
   - system responses and feedback
3. Document web-specific states:
   - default
   - loading
   - empty
   - error
   - success
   - permission or access-restricted states if relevant
4. Record constraints and implementation notes only when already known:
   - routing
   - responsive behavior
   - accessibility expectations
   - analytics or tracking
   - dependencies on backend or other surfaces
5. Add acceptance criteria and open questions.

## Output Structure

Structure the doc with:
- overview
- goal
- scope
- users
- entry points
- main flow
- UI states
- edge cases
- responsive and accessibility notes
- implementation notes
- acceptance criteria
- open questions

## Rules

- Keep the document grounded in the provided context. Mark unknowns as `[TBD]`.
- Prefer user-visible behavior over internal implementation detail.
- Treat loading, empty, error, and success states as first-class parts of the feature.
- Keep scope boundaries explicit so the doc stays useful for delivery.
- Write acceptance criteria in testable terms.
- Preserve existing product terminology when it is already established.

## Output Template

```markdown
# [Feature Name]

## Overview

[What this feature is and why it exists.]

## Goal

[What successful delivery enables for the user or product.]

## Scope

### In scope
- ...

### Out of scope
- ...

## Users

- [Primary user or role]

## Entry Points

- ...

## Main Flow

1. ...
2. ...
3. ...

## UI States

### Default
- ...

### Loading
- ...

### Empty
- ...

### Error
- ...

### Success
- ...

## Edge Cases

- ...

## Responsive And Accessibility Notes

- ...

## Implementation Notes

- ...

## Acceptance Criteria

- [ ] ...

## Open Questions

- [ ] ...
```
