---
name: tdd
description: Test-driven development with red-green-refactor loop. Use when the user wants to build a feature or fix a bug using TDD, mentions "red-green-refactor", wants tests written first, or asks for test-driven development.
---

# Test-Driven Development

## Core principle

Tests verify **behavior through public interfaces**, not implementation details. Code can change entirely; tests shouldn't break unless behavior changes.

## Anti-pattern: don't write all tests first

Writing all tests before any code produces tests that guess at behavior, couple to shape (data structures, signatures), and survive real changes while failing on innocent refactors.

**Correct**: one test → one implementation → repeat. Each cycle responds to what the previous cycle revealed.

```
WRONG: RED × N → GREEN × N
RIGHT: (RED → GREEN) × N
```

## Workflow

### 1. Align on interface and scope

Before writing anything:
- [ ] What does the public interface look like?
- [ ] Which behaviors matter most — confirm with user
- [ ] Design for testability (small interface, deep implementation)
- [ ] List the behaviors to test in priority order
- [ ] Get user approval

### 2. Tracer bullet

Write ONE test that exercises ONE behavior end-to-end:
- RED: write test → confirm it fails for the right reason
- GREEN: write the minimal code to pass
- This proves the path works before expanding

### 3. Incremental loop

For each remaining behavior:
- RED: write next test → must fail
- GREEN: minimal code to pass — no more than required
- Never anticipate future tests; never add speculative code

### 4. Refactor

After all tests pass:
- [ ] Extract duplication
- [ ] Deepen modules (push complexity behind simple interfaces)
- [ ] Run tests after every refactor step
- **Never refactor while RED**

## Checklist per cycle

```
[ ] Test describes behavior, not implementation
[ ] Test uses only public interfaces
[ ] Test would survive an internal refactor
[ ] Code added is the minimum to make it pass
[ ] No speculative features were added
```

## What good tests look like

```ts
// Good — describes a user-facing behavior
it('rejects checkout when cart is empty', async () => {
  const cart = new Cart();
  await expect(cart.checkout()).rejects.toThrow('Cart is empty');
});

// Bad — tests implementation detail
it('sets this._items to [] on construction', () => {
  const cart = new Cart();
  expect(cart._items).toEqual([]);
});
```

## Mocking

Mock at system boundaries only: external HTTP calls, databases, time, randomness. Never mock internal collaborators — if you need to mock a class you own to test another class you own, that's a design smell. Restructure so the unit can be tested through its public interface.
