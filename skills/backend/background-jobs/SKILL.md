---
name: background-jobs
description: Design and review background jobs, workers, queues, schedulers, and async processing flows with attention to retries, idempotency, observability, ordering, and failure recovery.
---

# Background Jobs

Use this skill when the user asks for:
- queue or worker design
- async processing review
- cron or scheduled task design
- job retry and failure handling
- offloading work from synchronous requests

## Goal

Build async workflows that are reliable, observable, and safe to retry.
Prefer explicit failure handling over hidden best-effort behavior.

## Workflow

1. Define what moves off the request path and why.
2. Identify job trigger, payload, side effects, and ownership.
3. Define retry behavior, idempotency rules, and dead-letter strategy.
4. Review ordering, concurrency, and duplicate delivery assumptions.
5. Add observability for enqueue, start, success, retry, and failure.
6. Define recovery steps for partial failure and stuck work.

## Rules

- Assume jobs may run more than once.
- Keep job payloads minimal and versionable.
- Avoid hidden dependencies on request-scoped state.
- Make retryable vs non-retryable failures explicit.
- Prefer durable state transitions over log-only coordination.
- Define timeout and backoff behavior intentionally.

## Review Areas

Inspect for:
- duplicate side effects
- poison messages and retry storms
- unbounded queue growth
- missing dead-letter handling
- missing visibility into backlog and failures
- jobs that should remain synchronous
