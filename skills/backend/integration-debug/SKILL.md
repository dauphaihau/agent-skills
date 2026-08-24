---
name: integration-debug
description: Debug backend integrations systematically across APIs, queues, databases, webhooks, and third-party services by reproducing failures, isolating boundaries, and verifying fixes with evidence.
---

# Integration Debug

Use this skill when the user asks for:
- debugging API integrations
- webhook, queue, or third-party service failures
- cross-service backend debugging
- investigation of flaky or environment-specific integration issues

## Goal

Reproduce the failure, isolate the broken boundary, fix it, and verify the system behavior end to end.
Prefer evidence over intuition.

## Workflow

1. Reproduce the issue with the narrowest reliable case.
2. Map the full integration path and each boundary crossing.
3. Compare expected vs actual payloads, timing, auth, and state transitions.
4. Use logs, traces, retries, and fixtures to isolate the failing boundary.
5. Fix the root cause, not the last visible symptom.
6. Verify both the success path and the failure-handling path.

## Rules

- Reduce the failing case before broadening the search.
- Check contracts, auth, and environment configuration early.
- Inspect retries, timeouts, ordering, and duplicate delivery behavior.
- Treat clocks, IDs, encodings, and serialization as common failure sources.
- Preserve evidence from logs or traces before changing too much at once.

## Common Sources

Common integration failures include:
- schema drift
- auth misconfiguration
- timeout mismatch
- retry duplication
- webhook signature errors
- environment-specific URLs or credentials
- clock skew and idempotency mismatch
