---
name: requirements-spec
description: Turn a feature, system, or initiative into a structured requirements spec with functional requirements, non-functional requirements, assumptions, constraints, scope boundaries, and acceptance criteria. Use when the user wants clear system or product requirements.
---

# Requirements Spec

Use this skill when the user asks for:
- functional requirements and non-functional requirements
- a structured requirements document
- system or product requirements for a feature
- clarification of scope, constraints, and acceptance criteria

## Goal

Turn an ambiguous request into a clear, reviewable requirements spec.
Separate behavior requirements from quality and operational expectations.

## Workflow

1. Identify the user goal, business goal, and system boundary.
2. Define in-scope and out-of-scope behavior.
3. Capture functional requirements as observable system behaviors.
4. Capture non-functional requirements as measurable quality attributes or constraints.
5. Record assumptions, dependencies, risks, and open questions.
6. Add acceptance criteria that make the requirements testable.

## Output Structure

Structure the spec with:
- overview
- goals
- scope
- out of scope
- assumptions
- constraints
- functional requirements
- non-functional requirements
- acceptance criteria
- open questions

## Rules

- Functional requirements describe what the system must do.
- Non-functional requirements describe how well the system must operate or constraints it must satisfy.
- Keep requirements testable and specific.
- Avoid mixing solution details into requirements unless they are real constraints.
- Prefer measurable NFRs where possible.
- Separate confirmed requirements from assumptions or questions.

## Non-Functional Areas

Common NFR categories include:
- performance
- reliability and availability
- scalability
- security
- privacy and compliance
- observability
- maintainability
- usability and accessibility

## Output Format

For each requirement, prefer:
- ID
- statement
- rationale
- priority
- measurable criteria when relevant

## Examples

See [PROMPT_EXAMPLES.md](PROMPT_EXAMPLES.md) for example user asks and [RESULT_EXAMPLES.md](RESULT_EXAMPLES.md) for example outputs.
