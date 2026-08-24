---
name: design-pattern-selection
description: Select an appropriate design pattern for a concrete coding problem and explain why it fits better than alternatives. Use when the user asks which pattern to use for a situation such as Factory, Strategy, Observer, Singleton, Adapter, or Decorator.
---

# Design Pattern Selection

Use this skill when the user asks for:
- which design pattern fits a problem
- pattern comparison for an implementation choice
- tradeoffs between patterns such as Factory vs Builder or Observer vs callbacks

## Goal

Choose the simplest pattern that solves the actual problem without adding accidental complexity.

## Workflow

1. Identify the concrete design pressure.
2. Separate the problem from the current implementation.
3. Compare the most plausible patterns and non-pattern alternatives.
4. Recommend one option with tradeoffs and failure modes.

## Rules

- Do not force a named pattern when a simpler design is enough.
- Explain why alternatives are weaker in this context.
- Prefer patterns that reduce coupling and clarify intent.
