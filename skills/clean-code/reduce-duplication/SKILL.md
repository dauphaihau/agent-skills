---
name: reduce-duplication
description: Identify repeated logic, repeated structure, and repeated knowledge, then refactor toward shared behavior without creating premature abstraction. Use when the user wants to apply DRY carefully.
---

# Reduce Duplication

Use this skill when the user asks for:
- removing duplication
- applying DRY
- extracting repeated logic into shared code

## Goal

Remove costly duplication while avoiding brittle abstractions that unify code with different reasons to change.

## Workflow

1. Identify repeated behavior, structure, or rules.
2. Check whether the repetition shares the same meaning and change pressure.
3. Extract the smallest useful shared abstraction.
4. Keep differences explicit where they matter.
