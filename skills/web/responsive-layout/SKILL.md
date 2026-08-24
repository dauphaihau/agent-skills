---
name: responsive-layout
description: Build and refine web layouts that work reliably across mobile, tablet, and desktop. Focus on structure, breakpoints, overflow, readability, and touch-safe interactions.
---

# Responsive Layout

Use this skill when the user asks for:
- responsive layout fixes
- mobile or tablet UI improvements
- breakpoint cleanup
- better adaptation of existing pages across screen sizes

## Goal

Make the layout stable, readable, and usable across common viewport sizes.
Prefer simple responsive structure over brittle one-off overrides.

## Workflow

1. Identify the main layout regions and their priority on smaller screens.
2. Start from the smallest practical layout and scale up.
3. Check stacking, wrapping, spacing, overflow, and alignment at each breakpoint.
4. Preserve clear hierarchy and tap targets as the layout changes.
5. Remove brittle fixes before adding more breakpoint-specific rules.

## Review Areas

Inspect for:
- overflow in both axes
- clipped text, buttons, and inputs
- unreadable line lengths
- crowded spacing on small screens
- touch target size and spacing
- broken grids, wrapping, and column collapse
- sticky headers, sidebars, or modals on mobile
- tables and dense data layouts
- inconsistent container widths and padding
- layout shifts caused by async content or media

## Rules

- Prefer existing breakpoint conventions used in the repo.
- Prefer fluid layouts before adding many hard breakpoints.
- Avoid fixed widths unless the surrounding system depends on them.
- Avoid viewport-sized sections that break on mobile browser chrome unless intentional.
- Ensure important actions remain visible and reachable on small screens.
- Keep content readable before preserving desktop composition.
- Treat scrolling, overflow, and keyboard behavior as part of the layout.

## Decision Order

When choosing a fix, prefer:

1. Better document flow
2. Better stacking or wrapping behavior
3. Better container sizing and spacing
4. Better breakpoint adjustments
5. Last-resort one-off overrides

## Common Fixes

Common responsive improvements include:
- collapsing multi-column layouts into single-column stacks
- reducing padding and gaps on narrow screens
- converting fixed widths to fluid widths or max widths
- allowing cards, filters, and controls to wrap naturally
- turning wide tables into scroll regions or alternate mobile views
- adjusting sticky elements for smaller viewports
- improving modal and drawer sizing on mobile

## Output Standard

The result should:
- avoid horizontal scrolling unless clearly intentional
- preserve task completion on mobile first
- maintain readable spacing and hierarchy at all sizes
- stay consistent with the existing design system
