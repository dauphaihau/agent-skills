---
name: consistent-ui
description: Keep web UI work consistent with the existing design system, tokens, spacing, typography, color usage, states, and accessibility patterns.
---

# Consistent UI

Use this skill when the user asks for:
- a new page, section, or component in an existing web app
- UI cleanup or visual consistency improvements
- alignment with an existing design system
- fixes for inconsistent spacing, typography, colors, or interaction patterns

## Goal

Produce UI that feels native to the current product instead of AI-generated.
Prefer consistency with the codebase over inventing new visual patterns.

## Workflow

1. Inspect the existing UI before changing anything.
2. Identify the source of truth:
   - shared UI components
   - design tokens
   - theme files
   - CSS variables
   - Tailwind config
   - typography and spacing conventions
3. Reuse existing primitives before creating new ones.
4. Match nearby patterns for:
   - layout
   - spacing
   - border radius
   - typography scale
   - colors
   - hover/focus/disabled states
5. Only introduce a new pattern if the codebase has no suitable equivalent.
6. If introducing a new pattern, keep it minimal and compatible with the current system.

## Rules

- Do not invent a parallel design system.
- Prefer existing components over raw HTML when equivalent components already exist.
- Prefer design tokens, CSS variables, theme helpers, or utility classes already used in the repo.
- Keep spacing on a deliberate scale. Avoid arbitrary one-off values unless the surrounding code already uses them.
- Keep typography consistent with the existing hierarchy and text styles.
- Reuse existing color roles for text, surfaces, borders, accents, and states.
- Ensure hover, active, focus, disabled, loading, empty, and error states are visually consistent.
- Preserve accessibility:
  - semantic HTML where possible
  - visible focus states
  - sufficient color contrast
  - labels for interactive controls
- Preserve responsive behavior already established in the app.
- Do not introduce visual noise just to make the UI look different.

## Decision Order

When making UI choices, prefer this order:

1. Existing shared component
2. Existing local pattern in the same feature
3. Existing design token or utility convention
4. Small extension of the current system
5. New pattern only as a last resort

## When Creating New UI

Before creating a new component or style, check:
- Is there already a matching component?
- Is there an established spacing/layout pattern nearby?
- Is there a token for this color/font/radius/shadow?
- Does this match the interaction style of the rest of the app?

## Output Standard

The result should:
- look like it belongs in the product already
- minimize one-off styles
- be easy to extend without duplicating design decisions
- remain consistent across light/dark mode if the app supports both
