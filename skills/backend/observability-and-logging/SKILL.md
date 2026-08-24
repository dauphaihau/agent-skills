---
name: observability-and-logging
description: Improve backend observability with structured logs, metrics, tracing, correlation IDs, actionable alerts, and event coverage that helps debug production behavior without leaking sensitive data.
---

# Observability And Logging

Use this skill when the user asks for:
- better backend logging
- observability review
- production debugging instrumentation
- metrics, traces, or alerting improvements

## Goal

Make production behavior understandable without drowning operators in noise.
Prefer structured, correlated signals that support diagnosis and decision-making.

## Workflow

1. Identify the critical request, job, and integration flows.
2. Define what must be visible in logs, metrics, and traces.
3. Ensure signals can be correlated with request IDs, user context, or job IDs when appropriate.
4. Review alert conditions for user impact, not incidental internal noise.
5. Remove or reduce low-signal logging that hides important events.

## Rules

- Prefer structured logs over ad hoc strings.
- Include identifiers that support traceability.
- Log state transitions and failures, not every internal detail.
- Avoid logging secrets, tokens, passwords, or unnecessary PII.
- Emit metrics for saturation, latency, throughput, and errors where relevant.
- Use tracing for cross-service or async flows when correlation is otherwise hard.

## Review Areas

Inspect for:
- missing correlation IDs
- noisy logs with low diagnostic value
- absent or weak error context
- lack of business-critical metrics
- missing visibility across queue or service boundaries
- alerts that are either too quiet or too noisy
