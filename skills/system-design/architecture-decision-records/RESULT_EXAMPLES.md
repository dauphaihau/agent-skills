# Result Examples

Human-only examples showing the difference between answering normally and answering with the `architecture-decision-records` skill.

## Example 1

### Prompt

```text
Write an ADR for choosing PostgreSQL as the primary database.
```

### Without Skill

```text
PostgreSQL is a strong choice for a primary relational database because it has good transaction support, strong tooling, and a mature ecosystem. It would be helpful to document why it was chosen over other options.
```

### With `architecture-decision-records`

```markdown
# ADR-001: Use PostgreSQL for primary database

## Status

Accepted

## Date

2026-04-22

## Context

The system stores relational data across users, teams, billing entities, and permissions. The team needs transactional safety for multi-step write operations and wants a mature ecosystem with strong migration tooling.

## Options Considered

### Option A: PostgreSQL
- Pros: ACID transactions, mature ecosystem, strong tooling, JSON support
- Cons: Requires connection management and scaling strategy

### Option B: MongoDB
- Pros: Flexible schema, simpler document modeling for some workloads
- Cons: Weaker fit for highly relational data and transactional workflows

### Option C: PlanetScale
- Pros: Managed MySQL, operational convenience
- Cons: Different constraints around relational features and vendor coupling

## Decision

We choose **PostgreSQL** because the system has strongly relational data, needs transactional integrity, and benefits from the surrounding tooling ecosystem.

## Consequences

- We need a clear migration strategy
- We need connection pooling in production
- We accept future scaling work if write volume grows significantly
```

## Example 2

### Prompt

```text
Document why we switched from REST handlers to tRPC.
```

### Without Skill

```text
You could explain that tRPC gives better type safety and a smoother developer experience, and note any tradeoffs compared with REST.
```

### With `architecture-decision-records`

```markdown
# ADR-002: Adopt tRPC for internal application APIs

## Status

Accepted

## Date

2026-04-22

## Context

The application currently maintains separate request/response types across frontend and backend boundaries. This creates duplication, weaker type guarantees, and more effort when evolving internal APIs.

## Options Considered

### Option A: Keep REST
- Pros: Familiar, standard, easy to expose publicly
- Cons: Manual type synchronization and duplicated schema maintenance

### Option B: Adopt tRPC
- Pros: End-to-end typing, less boilerplate, faster internal iteration
- Cons: Tighter coupling between client and server TypeScript stack

### Option C: Introduce GraphQL
- Pros: Flexible querying model, strong schema layer
- Cons: Higher setup and operational complexity for current needs

## Decision

We choose **tRPC** for internal application APIs because the main problem is duplicated type maintenance inside a TypeScript codebase, and tRPC removes that friction with less complexity than GraphQL.

## Consequences

- Internal API evolution becomes faster
- Public-facing APIs may still use REST where interoperability matters
- The stack is more strongly coupled to TypeScript
```

## Example 3

### Prompt

```text
Should this be an ADR or just a note in the docs?
```

### Without Skill

```text
If the decision is important and long-lasting, an ADR may make sense. If it is a smaller implementation detail, regular documentation is probably enough.
```

### With `architecture-decision-records`

```text
Use an ADR if the decision:
- is hard to reverse
- affects multiple parts of the system
- involved real tradeoffs
- will need explanation later

Examples that deserve an ADR:
- choosing a database
- adopting a framework
- changing auth strategy
- restructuring API boundaries

Examples that usually do not:
- renaming a helper
- moving files around
- tweaking local implementation details without architectural impact
```

## Example 4

### Prompt

```text
What does this skill produce?
```

### Without Skill

```text
It helps document technical decisions.
```

### With `architecture-decision-records`

```text
It produces:
- a structured ADR
- explicit context and constraints
- multiple options with tradeoffs
- a clear decision statement
- consequences of that decision
- a numbered markdown file in the project's ADR folder
```
