---
name: refactor
description: Systematic refactoring — improve structure without changing behavior. Use when the user wants to clean up code, reduce complexity, extract abstractions, or improve an existing implementation without adding features.
---
# Refactoring

## Rule zero: never refactor and change behavior at once

Every refactor commit must leave behavior identical. If you find a bug while refactoring, fix it in a separate commit before or after. Mixing behavior changes and structural changes makes both harder to review and revert.

## Process

### 1. Establish a safety net

Before touching anything:
- [ ] Are there tests covering the code to refactor?
- [ ] If not, write characterization tests first (tests that document current behavior, not desired behavior)
- [ ] Run the tests — they must be green before you start

### 2. Agree on the goal

Confirm with the user when scope, priorities, or the desired end state are unclear:
- What problem does the current code cause? (hard to read, hard to test, too slow, too coupled)
- What's the desired end state?
- What's out of scope?

### 3. Plan in micro-steps

Break the refactor into the smallest possible steps, each leaving tests green:

```
✓ Rename variable → run tests
✓ Extract function → run tests
✓ Move function → run tests
✓ Change call sites → run tests
```

Never take a step you can't reverse with Ctrl+Z if the tests go red.

### 4. Commit at each stable point

If commits are part of the workflow, prefer one logical change per commit:
- `rename: foo → fooBar`
- `extract: parseConfig from loadSettings`
- `move: helpers to utils/string.ts`

Small commits make bisect and revert trivial.

## Common patterns

### Extract function

When a block of code has a single clear purpose, extract it:
```ts
// Before
function processOrder(order) {
  const tax = order.subtotal * 0.08;
  const total = order.subtotal + tax;
  // ...10 more lines
}

// After
function calculateTotal(subtotal: number): number {
  return subtotal * 1.08;
}
function processOrder(order) {
  const total = calculateTotal(order.subtotal);
  // ...
}
```

### Deepen modules

Push complexity behind simple interfaces. A function that does one thing is a deep module even if it has complex internals.

### Reduce parameter count

When a function takes >3 parameters, group related ones into an object:
```ts
// Before
function createUser(name, email, role, teamId, isActive) {...}

// After
function createUser(opts: CreateUserOpts) {...}
```

### Eliminate duplication

Three occurrences of the same pattern warrant extraction. Two is coincidence. One is just code.

## What NOT to do

- Don't add features during a refactor
- Don't change external APIs without a migration plan
- Don't "improve" code that has no tests — write tests first
- Don't refactor just because it's different from your preferred style
- Don't break backward compatibility without a deprecation path

## Checklist

```
[ ] Tests are green before starting
[ ] Goal is clearly defined
[ ] Each step leaves tests green
[ ] No behavior changes mixed in
[ ] Commits are small and descriptive
[ ] Tests still pass at the end
```
