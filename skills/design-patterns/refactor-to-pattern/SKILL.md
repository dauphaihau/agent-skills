---
name: refactor-to-pattern
description: Reshape existing code into a clearer design pattern when the current structure has duplication, coupling, or branching pressure that a pattern can address. Use when the user wants a targeted refactor toward a named pattern.
---

# Refactor To Pattern

Use this skill when the user asks for:
- refactoring code into a pattern
- reducing branching or duplication with a pattern
- improving extensibility using a known pattern

## Goal

Use a pattern as a refactoring tool, not as a stylistic preference.

## Workflow

1. Identify the pain in the current structure.
2. Select the smallest useful pattern.
3. Move responsibilities into explicit roles.
4. Verify that the refactor reduced complexity instead of relocating it.
