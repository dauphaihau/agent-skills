---
name: feature-ui-patterns
description: Suggest UI patterns for an implemented or planned feature based on common product-grade and enterprise application handling. Use when the backend or core feature exists but the user wants help deciding how the UI should look, what states it needs, and how mature products typically present the workflow.
---

# Feature UI Patterns

Use this skill when the user asks for:
- UI suggestions for a new or partially implemented feature
- how a feature should look in the product
- how mature or enterprise apps usually present a workflow
- product-grade guidance for feature placement, states, actions, and surrounding UX

## Goal

Turn a feature capability into a practical UI recommendation.
Focus on how strong products expose the workflow, reduce user confusion, and handle real-world states and controls.

## Workflow

1. Identify the feature boundary and what already exists:
   - backend or API availability
   - user goal
   - triggering surface
   - constraints already known
2. Define the primary UI job:
   - where the feature should live
   - when the user discovers it
   - what the main action is
   - what supporting context the UI should provide
3. Compare common product patterns:
   - inline action vs dedicated screen
   - one-step action vs guided flow
   - minimal UX vs enterprise-grade controls
4. Recommend a concrete UI shape:
   - placement
   - information hierarchy
   - actions and secondary actions
   - copy and helper text
   - empty, loading, error, and success states
5. Separate recommendations into:
   - recommended v1
   - product-grade additions
   - enterprise-grade additions

## Review Areas

Inspect and recommend around:
- placement in the existing UI
- primary and secondary actions
- supporting copy and inline guidance
- validation, confirmation, and recovery
- loading, empty, error, and success states
- permissions, roles, and admin controls
- auditability, history, and supportability when relevant
- responsive and accessibility implications

## Output Format

Report:
- current capability
- likely UI placement
- recommended workflow
- required states
- product-grade additions
- enterprise-grade additions
- recommended v1

## Rules

- Start from the user job, not the API shape.
- Prefer the smallest clear UI that can grow well.
- Treat surrounding context as part of the feature, not optional polish.
- Separate must-have UI from maturity upgrades.
- Be explicit when a pattern is common but not necessary for v1.
- If context is thin, make assumptions visible instead of pretending certainty.
