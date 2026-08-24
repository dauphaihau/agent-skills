---
name: ioc-and-injection
description: Design or review inversion of control and dependency injection usage so components depend on stable contracts instead of concrete implementations. Use when the user wants help with IoC, DI, composition roots, or testable wiring.
---

# IoC And Injection

Use this skill when the user asks for:
- inversion of control guidance
- dependency injection design or review
- composition root or wiring structure
- making dependencies easier to substitute in tests

## Goal

Use IoC and DI to improve replaceability and boundary control without scattering container magic through the codebase.

## Rules

- Prefer explicit wiring over hidden framework behavior.
- Inject stable abstractions, not incidental wrappers.
- Keep composition roots centralized where possible.
- Do not add DI ceremony unless substitution or isolation actually matters.
