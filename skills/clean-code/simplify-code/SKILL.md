---
name: simplify-code
description: Simplify code by reducing branching, nesting, indirection, and unnecessary flexibility. Use when the user wants to apply KISS or remove complexity that no longer pays for itself.
---

# Simplify Code

Use this skill when the user asks for:
- simpler code
- fewer branches or indirections
- applying KISS or YAGNI
- removing unnecessary flexibility

## Goal

Make code easier to read, change, and verify by stripping away avoidable complexity.

## Rules

- Prefer straightforward flow over cleverness.
- Delete abstraction before adding more.
- Remove options that the system does not actually need.
- Keep the dominant use case obvious in the code.
