---
name: react-component-structure
description: Structures React components with proportional file organization, companion files, and nested component boundaries. Use when the user asks to create, scaffold, organize, or implement a React component, dialog, modal, section, or UI piece in a web codebase.
---

# React Component Structure

## Quick start

Create or implement a React component based on the user's prompt.

Match existing project patterns before introducing new structure.

## Workflow

1. Inspect nearby components in the same feature or shared UI area.
2. Choose the smallest structure that fits the component.
3. Keep the root component focused on composition and primary logic.
4. Extract local files only when they improve clarity.

## Structure rules

Use a single file for a truly self-contained component:

```text
ComponentName.tsx
```

Use a folder when the component has supporting UI pieces or local support files:

```text
ComponentName/
  index.ts
  ComponentName.tsx
```

Expand only when justified:

```text
ComponentName/
  index.ts
  ComponentName.tsx
  ComponentNameError.tsx
  constants.ts
  types.ts
  utils.ts
```

Use a nested component folder when a child component has its own subcomponents or support files:

```text
ComponentName/
  index.ts
  ComponentName.tsx
  ChildComponent/
    index.ts
    ChildComponent.tsx
    ChildComponentItem.tsx
    types.ts
```

## Extraction rules

Extract a separate file when one of these is true:
- a distinct UI/state section becomes substantial
- pure helpers are reused within the component bundle
- local types improve readability
- local constants reduce noise in the root file
- a child component becomes complex enough to deserve its own local structure

Do not create extra files for trivial content.

## File rules

- `ComponentName.tsx` owns composition, layout, and primary logic
- `index.ts` is re-export only
- `types.ts` is for local types only
- `constants.ts` is for local labels, config, limits, or option lists
- `utils.ts` is for pure local helpers, not React hooks or render logic

## Naming rules

- Never name the root file `index.tsx`
- Prefer explicit names such as `ExportUsersError.tsx`
- Avoid vague names like `helpers.tsx` or `misc.tsx`
- Apply the same rules recursively if a child component becomes complex
- Prefer a nested folder over a large flat file list when one child has its own internal structure

## Output standard

The resulting component structure should:
- stay minimal for simple UI
- scale cleanly for complex UI
- be easy to navigate
- avoid oversized root files
- avoid boilerplate-only companion files
