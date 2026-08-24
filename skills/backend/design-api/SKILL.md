---
name: design-api
description: Design or refine backend APIs with clear resource boundaries, request and response contracts, validation rules, error handling, pagination, versioning, and operational constraints.
---

# Design API

Use this skill when the user asks for:
- a new backend API design
- refinement of existing endpoints
- request and response contract design
- help shaping REST, RPC, or internal service interfaces

## Goal

Design APIs that are clear, stable, predictable, and practical to operate.
Prefer explicit contracts and simple semantics over clever endpoint design.

## Workflow

1. Identify the consumer, core use case, and ownership boundary.
2. Define resources or actions and keep the surface area small.
3. Specify request shape, validation rules, response shape, and error contract.
4. Define pagination, filtering, sorting, and idempotency requirements where relevant.
5. Clarify authorization, rate limits, and observability expectations.
6. Check whether the API will still make sense as the domain grows.

## Rules

- Design around domain behavior, not database tables.
- Prefer predictable naming and consistent field shapes.
- Keep write APIs explicit about side effects.
- Define errors as part of the contract, not an afterthought.
- Avoid leaking internal implementation details in public contracts.
- Call out required vs optional fields clearly.
- Specify time formats, enum values, and nullability explicitly.

## Review Areas

Inspect for:
- boundary clarity
- naming consistency
- validation and error semantics
- pagination and filtering strategy
- backward compatibility
- auth and permission expectations
- operational concerns such as rate limits and tracing
