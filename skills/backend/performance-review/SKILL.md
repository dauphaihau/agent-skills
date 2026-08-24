---
name: performance-review
description: Review backend codepaths for latency, throughput, contention, memory pressure, query cost, caching behavior, and unnecessary work. Focus on measurable bottlenecks and practical fixes.
---

# Performance Review

Use this skill when the user asks for:
- backend performance review
- slow endpoint investigation
- database or cache performance concerns
- throughput or resource efficiency improvements

## Goal

Find the dominant bottlenecks and remove wasted work.
Prefer measurement-backed fixes over speculative micro-optimizations.

## Workflow

1. Identify the slow or expensive path and the relevant SLO or expectation.
2. Break the path into network, compute, storage, and serialization cost.
3. Check query count, query shape, caching, batching, and concurrency behavior.
4. Inspect hot loops, repeated parsing, unnecessary allocations, and blocking operations.
5. Recommend the smallest change that removes the main bottleneck.

## Rules

- Measure before and after when possible.
- Optimize the dominant cost first.
- Flag N+1 queries and repeated remote calls early.
- Treat serialization and payload size as part of performance.
- Prefer simpler architecture over caching around avoidable waste.
- Call out tradeoffs in consistency, memory, and operational complexity.

## Review Areas

Inspect for:
- slow queries and missing indexes
- N+1 database or API patterns
- repeated work inside loops
- unnecessary synchronous waiting
- oversized payloads
- cache misuse or stampede risk
- contention on shared resources
