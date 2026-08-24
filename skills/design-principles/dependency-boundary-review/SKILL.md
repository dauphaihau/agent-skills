---
name: dependency-boundary-review
description: Review dependency direction, module boundaries, and coupling between layers, services, and components. Use when the user wants to reduce entanglement or verify that the architecture enforces clean boundaries.
---

# Dependency Boundary Review

Use this skill when the user asks for:
- dependency review
- boundary review between modules or layers
- coupling or architecture entanglement analysis

## Goal

Ensure dependencies point in sensible directions and boundaries protect the model from implementation leakage.

## Review Areas

Inspect for:
- inward vs outward dependency direction
- boundary leaks across layers
- infrastructure concerns mixed into domain code
- circular or unstable dependencies
- overexposed internal details
