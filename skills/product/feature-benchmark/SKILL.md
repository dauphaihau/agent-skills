---
name: feature-benchmark
description: Compare an implemented feature against common patterns used by strong products and mature apps. Use when a feature already exists and the user wants to know how product-grade apps typically handle the same workflow.
---

# Feature Benchmark

Use this skill when the user asks for:
- comparison against strong products
- benchmarking a feature against common product patterns
- identifying what is missing for product-grade quality
- understanding how mature apps usually handle the same workflow

## Goal

Compare the current feature to common high-quality patterns.
Highlight missing capabilities, polish gaps, and risky simplifications.

## Workflow

1. Identify the core user workflow and the feature boundary.
2. Summarize the current implementation in product terms, not code terms.
3. Compare it against common patterns seen in mature products.
4. Separate must-have gaps from nice-to-have polish.
5. Recommend the smallest changes with the highest product impact.

## Review Areas

Inspect for:
- workflow completeness
- empty, loading, error, and success states
- permissions and role behavior
- recoverability and user feedback
- settings, history, and audit expectations
- collaboration, notifications, and edge cases
- admin and support workflows when relevant

## Output Format

Report:
- current behavior
- common product pattern
- gap
- recommended improvement
- priority
