---
name: design-principles-review
description: Review code and modules against design principles such as SOLID, separation of concerns, composition over inheritance, and dependency direction. Use when the user wants structural design feedback rather than style feedback.
---

# Design Principles Review

Use this skill when the user asks for:
- design-principles review
- structural code review
- feedback on module and class design

## Goal

Evaluate whether the code’s structure supports change, testing, and extension without spreading coupling.

## Review Areas

Inspect for:
- responsibility boundaries
- coupling and cohesion
- dependency direction
- inheritance vs composition choices
- interface shape and module seams

## Rules

- Focus on changeability, not textbook purity.
- Prefer principles that simplify the actual system.
- Flag structural issues that will compound over time.
