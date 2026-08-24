# Result Examples

Human-only examples showing the difference between answering normally and answering with the `caveman` skill.

## Example 1

### Prompt

```text
Why is this React component re-rendering so often?
```

### Without Skill

```text
This React component is probably re-rendering often because one or more props are changing identity on each render. Common causes include inline object literals, inline functions, or parent state updates that propagate downward.
```

### With `caveman`

```text
Parent re-render or prop ref change. Common cause: inline obj/fn. Check props first.
```

## Example 2

### Prompt

```text
Explain database connection pooling.
```

### Without Skill

```text
Database connection pooling is a technique where the application reuses a small set of open database connections instead of creating a new connection for every request. This reduces connection overhead and improves performance under load.
```

### With `caveman`

```text
Pool = reuse DB conn. Skip reconnect cost -> faster under load.
```

## Example 3

### Prompt

```text
Should I run this SQL statement that deletes all rows?
```

### Without Skill

```text
Be careful. If this statement deletes all rows, you should verify that you have a backup and that you are targeting the correct environment before running it.
```

### With `caveman`

```text
Warning: destructive. Verify backup. Verify env. Then run.
```

## Example 4

### Prompt

```text
ImportUsersUseCase.php
what this file does?
```

### Without Skill

```text
This use case handles bulk user imports from a CSV file in two memory-efficient streaming passes:

Pass 1 - Validation & counting:
- Opens the CSV as a stream
- Validates that required headers (`name`, `email`, `password`) are present
- Counts total data rows without loading the file into memory

Record creation & batch setup:
- Creates a `UserImport` tracking record in the DB with status `Pending`
- Dispatches an empty Laravel job batch with `then`/`catch` callbacks that update the import status and broadcast completion/failure

Pass 2 - Chunked job dispatch:
- Streams the file again, skipping the header
- Groups rows into 500-row chunks
- Adds a `ProcessImportChunk` job per chunk to the batch
- Passes context needed for row-level error reporting

Return:
- Sets status to `Processing`
- Returns the `importId` so the caller can track progress
```

### With `caveman`

```text
CSV import orchestrator. Two-pass stream approach:

Pass 1 - validate headers + count rows (O(1) memory)
Pass 2 - re-stream file, chunk rows into ProcessImportChunk jobs

Flow:
1. Open file stream via Storage::disk
2. Validate headers (name, email, password required)
3. Count non-empty rows
4. Create UserImport DB record (status: Pending)
5. Dispatch empty Laravel Bus::batch with then/catch callbacks
6. Re-stream file -> group rows into 500-row chunks -> batch->add(ProcessImportChunk)
7. Set status -> Processing, return importId

Batch callbacks: on finish -> status Completed + broadcast ImportCompleted. On fail -> status Failed + broadcast.
```
