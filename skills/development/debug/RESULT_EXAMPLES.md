# Result Examples

Human-only examples showing the difference between answering normally and answering with the `debug` skill.

## Example 1

### Prompt

```text
The checkout success page never loads.
```

### Without Skill

```text
That sounds like a routing or state bug after checkout completes. We should inspect the redirect logic and make sure the success page route is configured correctly.
```

### With `debug`

```text
First I need a reliable reproduction:
- what exact steps reach the broken state?
- does it happen every time or only for certain carts?
- did this start after a recent deploy or dependency update?

Expected:
- after successful checkout, user lands on the success page

Actual:
- payment completes, but navigation does not reach the success page

First hypothesis:
- checkout completion succeeds, but the post-success navigation condition is not being satisfied

Next step:
- trace the checkout completion path end to end before changing code
```

## Example 2

### Prompt

```text
CSV import sometimes stalls halfway through.
```

### Without Skill

```text
This could be related to background jobs, file parsing, or large CSV sizes. We should inspect the importer and maybe add more logging.
```

### With `debug`

```text
This is intermittent, so treat it differently.

First:
1. define the smallest CSV that still reproduces the stall
2. check whether the stall correlates with row count, data shape, or concurrency
3. add structured logging around import boundaries: file read, chunk dispatch, chunk completion, final status update

Expected:
- import progresses until all rows are processed and status completes

Actual:
- import reaches an intermediate point and stops advancing

Initial hypothesis:
- one chunk or completion transition is failing silently, leaving the import in a non-terminal state
```

## Example 3

### Prompt

```text
Users are getting duplicate save requests.
```

### Without Skill

```text
There may be multiple event handlers or duplicate API calls. We should inspect the save flow and make sure the request is only triggered once.
```

### With `debug`

```text
Do not fix yet. First isolate.

Expected:
- one user save action produces one save request

Actual:
- one apparent save action sometimes produces duplicate requests

First hypothesis:
- the save boundary is being subscribed or triggered more than once

Isolation plan:
1. reproduce with one minimal save action
2. add logging at the UI trigger, debounced save layer, and network request boundary
3. find the first point where one action becomes two events
```

## Example 4

### Prompt

```text
What does this skill produce?
```

### Without Skill

```text
It helps troubleshoot bugs in a more structured way.
```

### With `debug`

```text
It produces a systematic debugging flow:
- reproduce first
- state expected vs actual
- form one falsifiable hypothesis
- isolate the failing boundary
- make the smallest fix
- verify the bug is gone and no regressions were introduced
```
