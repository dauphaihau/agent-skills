---
name: review-api-contract
description: Review an API contract for clarity, compatibility, consistency, validation, error semantics, and consumer ergonomics. Focus on practical contract quality rather than implementation details.
---

# Review API Contract

Use this skill when the user asks for:
- API contract review
- feedback on endpoint request or response shapes
- review of OpenAPI, JSON schema, or endpoint docs
- compatibility or consistency checks across APIs

## Goal

Find contract flaws before they become implementation or integration problems.
Prioritize consumer clarity, consistency, and backward compatibility.

## Workflow

1. Identify the API consumer and the intended use cases.
2. Review request fields, response fields, and error shapes together.
3. Check naming, nullability, optionality, and enum behavior.
4. Inspect pagination, filtering, and sorting semantics.
5. Check for backward compatibility risks and ambiguous meanings.
6. Report the highest-impact contract issues first.

## Rules

- Treat the contract as a product for consumers.
- Prefer one clear meaning per field.
- Flag ambiguous null, empty, and missing-field behavior.
- Flag inconsistent naming across similar endpoints.
- Flag unstable or implementation-leaking response fields.
- Require explicit error semantics for validation, auth, rate limit, and conflict cases.
- Separate confirmed issues from open questions.

## Common Findings

Common contract issues include:
- overloaded fields with multiple meanings
- optional fields that are actually required in practice
- inconsistent pagination metadata
- unclear time zone or date formats
- unstable enum expansion behavior
- missing conflict or idempotency semantics
- error shapes that vary per endpoint without reason
