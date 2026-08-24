---
name: review-design-pattern-usage
description: Review whether existing design pattern usage is appropriate, over-engineered, incomplete, or misapplied. Use when the user wants feedback on a current Factory, Singleton, Observer, Strategy, Adapter, or other pattern-based implementation.
---

# Review Design Pattern Usage

Use this skill when the user asks for:
- review of an existing pattern implementation
- whether a pattern is helping or hurting
- detection of over-engineering around patterns

## Goal

Determine whether the pattern improves the design or only adds indirection and jargon.

## Review Areas

Inspect for:
- real problem-pattern fit
- unnecessary layers or interfaces
- hidden coupling
- extensibility claims that are not used
- testability and readability impact

## Rules

- Flag patterns that exist only to look architectural.
- Prefer simpler structure when the pattern buys little.
- Distinguish correct pattern mechanics from good design outcomes.
