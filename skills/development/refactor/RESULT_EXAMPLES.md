# Result Examples

Human-only examples showing the difference between answering normally and answering with the `refactor` skill.

## Example 1

### Prompt

```text
Refactor this checkout service. It works, but it is too hard to follow.
```

### Without Skill

```text
You could split the checkout service into smaller functions, reduce duplication, and move some of the logic into helper modules so the flow is easier to understand.
```

### With `refactor`

```text
Before touching structure, establish a safety net:
- confirm existing checkout tests cover the current behavior
- if not, add characterization tests first
- run them green before refactoring

Then refactor in micro-steps:
1. extract pricing calculation
2. extract payment submission
3. extract post-checkout notification flow
4. rename unclear variables and methods
5. rerun tests after each step

Important constraint:
- do not change checkout behavior in the same change set
```

## Example 2

### Prompt

```text
Can you clean up this importer and also fix the validation bug?
```

### Without Skill

```text
Yes. We can refactor the importer to be cleaner and also correct the validation issue while we are there.
```

### With `refactor`

```text
These should be split.

Why:
- refactoring must preserve behavior
- the validation bug is a behavior change

Safer sequence:
1. add or confirm a test that exposes the validation bug
2. fix the bug in its own change
3. return to green
4. refactor the importer structure separately with behavior locked by tests
```

## Example 3

### Prompt

```text
This function takes six parameters and repeats the same setup logic everywhere.
```

### Without Skill

```text
You could probably reduce the parameter list and extract some shared setup code into a reusable helper.
```

### With `refactor`

```text
Refactor target is clear:
- reduce parameter count
- eliminate duplicated setup logic

Safe plan:
1. verify tests around current callers
2. introduce a parameter object without changing behavior
3. migrate call sites incrementally
4. extract shared setup after the call shape stabilizes
5. run tests after each step
```

## Example 4

### Prompt

```text
What does this skill produce?
```

### Without Skill

```text
It helps improve code structure.
```

### With `refactor`

```text
It produces a safe structural-change workflow:
- tests or characterization tests first
- a clear refactor goal
- micro-steps that keep behavior unchanged
- no bug fixes mixed into the refactor
- verification after each stable step
```
