---
name: clean-code-review
description: Review code for maintainability, readability, duplication, naming quality, unnecessary abstraction, and avoidable complexity. Use when the user wants feedback through clean-code principles such as DRY, KISS, YAGNI, cohesion, and readability.
---

# Clean Code Review

Use this skill when the user asks for:
- a clean code review
- maintainability feedback
- readability or simplicity issues in code

This skill is the broad review entry point for clean-code issues.
Use narrower follow-on skills when the problem is clearly concentrated in one area:
- `readability-refactor` for naming, local clarity, and comprehension
- `reduce-duplication` for repeated logic, repeated structure, or repeated knowledge
- `simplify-code` for excessive branching, indirection, or unnecessary flexibility

## Goal

Find the highest-cost clarity and maintainability issues before they become structural debt.

## Review Areas

Inspect for:
- duplication
- unclear naming
- names that hide whether a value is single or a collection
- large or mixed-responsibility functions
- needless abstraction
- deep nesting and branching
- speculative design

## Rules

- Tie each finding to a maintenance cost.
- Prefer concrete examples over style slogans.
- Use DRY, KISS, and YAGNI as heuristics, not dogma.
- When one issue category clearly dominates, reference the narrower clean-code skill that best fits the follow-on work.
