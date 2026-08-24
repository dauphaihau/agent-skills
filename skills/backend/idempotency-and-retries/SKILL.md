---
name: idempotency-and-retries
description: Design and review backend operations for safe retries, duplicate delivery, concurrency races, and exactly-once illusions. Focus on idempotent behavior, deduplication, and failure recovery.
---

# Idempotency And Retries

Use this skill when the user asks for:
- idempotent endpoint design
- retry-safe backend operations
- duplicate request handling
- queue or webhook retry correctness
- prevention of repeated side effects

## Goal

Make operations safe under retries, duplicate delivery, and partial failure.
Prefer explicit idempotency guarantees over assumptions about single execution.

## Workflow

1. Identify operations with external or irreversible side effects.
2. Determine where retries can originate: client, proxy, worker, or provider.
3. Define the idempotency key, deduplication boundary, and result reuse behavior.
4. Review concurrency and race conditions around the same logical operation.
5. Define timeout, retry, and compensation behavior for partial completion.

## Rules

- Assume duplicate delivery will happen.
- Do not equate "usually once" with "exactly once".
- Store enough state to recognize a repeated logical operation.
- Define the lifetime and scope of idempotency keys explicitly.
- Make success-after-timeout behavior consistent and observable.
- Treat external calls and background jobs as retry participants too.

## Review Areas

Inspect for:
- duplicate writes or charges
- races around create-or-update flows
- retries without deduplication state
- inconsistent results for the same idempotency key
- hidden non-idempotent side effects in supposedly safe operations
