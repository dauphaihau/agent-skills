---
name: debug
description: Systematic debugging process — reproduce, isolate, fix, verify. Use when the user reports a bug, something is broken, behavior is unexpected, or they say "it's not working".
---

# Systematic Debugging

## Process

### 1. Reproduce first

Before reading code, establish a **reliable reproduction**:
- What exact steps trigger it?
- Is it 100% reproducible or intermittent?
- Which environment / version does it occur in?

If you can't reproduce it, you can't verify a fix.

### 2. Understand expected vs actual

State precisely:
- **Expected**: what should happen
- **Actual**: what does happen
- **Delta**: what changed recently (deploy, config, dependency update)

### 3. Form a hypothesis

Read the relevant code path end-to-end. Form one falsifiable hypothesis before changing anything:
> "I think the bug is X because Y."

Resist the urge to try random fixes — each change obscures the signal.

### 4. Isolate

Narrow the blast radius:
- Add logging / breakpoints at the boundary between working and broken
- Binary search: comment out half, does the bug persist?
- Simplify inputs to the smallest case that still reproduces

### 5. Fix

Make the **smallest change** that corrects the behavior:
- One logical change per commit
- If you need to refactor to fix, do it in a separate prior commit
- Don't fix unrelated issues in the same change

### 6. Verify

After the fix:
- [ ] Reproduce the original bug with the fix applied — confirm it's gone
- [ ] Run existing tests — confirm nothing regressed
- [ ] Add a test that would have caught this bug (if feasible)
- [ ] Check adjacent code for the same pattern

## Common traps

| Trap | What to do instead |
|---|---|
| Fixing without reproducing | Always reproduce first |
| Changing multiple things at once | One hypothesis, one change |
| Assuming the bug is where the error appears | Trace the call stack up |
| Ignoring recent changes | `git log --since="2 days ago"` first |
| Fixing symptoms, not root cause | Ask "why did this happen?" one more time |

## Intermittent bugs

For bugs that don't reproduce reliably:
1. Add structured logging at suspected boundaries
2. Look for race conditions, missing awaits, shared mutable state
3. Check if behavior varies by timing, concurrency, or data shape
4. Reproduce under load or with parallel execution

## Useful commands

```bash
# What changed recently
git log --oneline -20
git diff HEAD~1

# Find where a value comes from
grep -r "functionName\|variableName" src/

# Run a single test to isolate
npx vitest run path/to/test.ts
```
