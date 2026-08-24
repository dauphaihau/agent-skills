---
name: database-schema-review
description: Review database schema design for correctness, normalization tradeoffs, indexing, constraints, data lifecycle, migration safety, and fit with the domain model and query patterns.
---

# Database Schema Review

Use this skill when the user asks for:
- schema review
- migration review
- table design feedback
- index or constraint guidance
- database modeling for a new backend feature

## Goal

Ensure the schema supports the domain cleanly and performs predictably under real query patterns.
Prefer explicit constraints and safe evolution over convenient but fragile design.

## Workflow

1. Identify core entities, relationships, and invariants.
2. Review expected reads, writes, filters, and update frequency.
3. Check key choice, nullability, uniqueness, and foreign key behavior.
4. Review indexing against actual access patterns.
5. Inspect migration safety, backfill needs, and rollback risk.
6. Check archival, deletion, and retention behavior where relevant.

## Rules

- Model invariants in the database when feasible.
- Add indexes for real query paths, not guesswork.
- Be explicit about uniqueness and ownership constraints.
- Avoid nullable fields that hide multiple states.
- Review migration safety for large tables and live traffic.
- Call out denormalization tradeoffs explicitly.

## Common Findings

Common issues include:
- missing unique constraints
- foreign keys without supporting indexes
- indexes that do not match filters or sort order
- overloaded status columns
- soft delete complexity without lifecycle policy
- migrations that rewrite large tables unsafely
