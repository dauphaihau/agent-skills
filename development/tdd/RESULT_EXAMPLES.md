# Result Examples

Human-only examples showing the difference between answering normally and answering with the `tdd` skill.

## Example 1

### Prompt

```text
Add password reset using TDD.
```

### Without Skill

```text
We should add a password reset endpoint, implement the token validation logic, send a reset email, and then write tests for the happy path and failure cases.
```

### With `tdd`

```text
First, lock the public behavior before implementation.

Proposed first behavior to test:
- user can request a password reset for a valid email

Tracer bullet:
1. RED: write one failing integration test against the public reset endpoint
2. GREEN: add the minimum code to accept the request and return the expected response
3. Repeat for token validation, password update, and invalid-token handling

First test target:
- `POST /password-reset/request` returns success for an existing user

I would not write all reset tests up front. One behavior, one passing cycle.
```

## Example 2

### Prompt

```text
Write tests first for this checkout bug.
```

### Without Skill

```text
We should add tests around checkout, especially for totals, payment submission, and error handling, then update the checkout code to make those tests pass.
```

### With `tdd`

```text
Start with the bug's observable behavior, not internal helpers.

First failing test:
- given a cart with one discounted item, when checkout runs, then the charged total matches the discounted total

Why this first:
- it captures the reported bug through the public checkout interface
- it avoids locking tests to calculator internals

Then:
1. RED: write that single failing test
2. GREEN: make the minimum pricing fix
3. RED: add the next behavior only if needed, for example tax + discount interaction
```

## Example 3

### Prompt

```text
Can you do TDD for this CSV import feature?
```

### Without Skill

```text
Yes. We can write tests for CSV parsing, validation, chunking, and status updates, then implement the importer step by step until everything passes.
```

### With `tdd`

```text
Yes, but not by writing all import tests first.

Public interface to confirm first:
- what is the entry point: `importUsers(file)` or `submitImport(command)`?

Highest-priority behaviors to test first:
1. valid CSV creates an import record
2. invalid headers are rejected
3. processing runs asynchronously and updates status

Tracer bullet:
- RED: valid CSV submission creates an import and returns `importId`
- GREEN: implement only enough to persist the import and return the ID

After that, add one failing test at a time for header validation and background processing.
```

## Example 4

### Prompt

```text
What does good TDD look like here?
```

### Without Skill

```text
Good TDD means writing tests before code, covering important cases, and keeping the implementation aligned with the tests.
```

### With `tdd`

```text
Good TDD here means:
- test behavior through the public interface
- write one failing test at a time
- implement the minimum code to pass
- refactor only after green

Bad TDD here would be:
- writing five tests up front
- mocking internal collaborators
- testing private helpers instead of end-to-end behavior
```
