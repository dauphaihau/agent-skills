---
name: readability-refactor
description: Refactor code for clearer naming, smaller units, cleaner flow, and better local comprehension. Use when code works but is hard to read or reason about.
---

# Readability Refactor

Use this skill when the user asks for:
- making code easier to read
- improving naming and local clarity
- refactoring confusing but working code

## Goal

Improve comprehension speed for the next reader without changing behavior.

## Review Areas

Inspect for:
- misleading names
- unclear variable and function names
- collection names that hide whether a value is single or multiple
- hidden side effects
- mixed abstraction levels
- long functions
- unclear data flow

## Rules

- Optimize for understanding on first read.
- Prefer explicit intent over compactness.
- Use meaningful variable and function names that reveal intent.
- Prefer names that clearly signal a collection versus a single value.
- Use plural names for straightforward lists when that improves clarity.
- Allow collective or domain terms like `data`, `children`, `history`, `content`, `queue`, `media`, or `series` when they are the clearest name.
- Keep related ideas physically close together.
