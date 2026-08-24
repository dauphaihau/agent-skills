# Result Examples

Human-only examples showing the difference between answering normally and answering with the `improve-codebase-architecture` skill.

## Example 1

### Prompt

```text
Explore this codebase and suggest architectural improvements.
```

### Without Skill

```text
You could improve the architecture by reducing duplication, organizing files more clearly, and separating concerns better. It may also help to add more tests around critical logic and clean up large files.
```

### With `improve-codebase-architecture`

```text
I found three strong deepening candidates:

1. Notification assembly + delivery pipeline
- Cluster: `NotificationService`, `EmailTemplateBuilder`, `SendEmailJob`, `NotificationPreferences`
- Why coupled: one user action fans through four shallow modules that jointly own one concept: "decide, shape, and deliver a notification"
- Dependency category: true external
- Test impact: replace isolated template/unit tests with boundary tests at the notification module interface

2. Report generation + export formatting
- Cluster: `ReportQuery`, `ReportPresenter`, `CsvExporter`, `PdfExporter`
- Why coupled: callers bounce between query, shaping, and export modules to finish one report use case
- Dependency category: local-substitutable
- Test impact: replace exporter-specific tests with interface-level report generation tests

3. Session orchestration + persistence sync
- Cluster: session manager, session store, websocket event handlers
- Why coupled: lifecycle rules are split across state updates and transport callbacks
- Dependency category: in-process
- Test impact: replace shallow store/event tests with boundary tests over session transitions

Which of these would you like to explore?
```

## Example 2

### Prompt

```text
We keep touching five files just to complete one billing action. Can you propose better architecture?
```

### Without Skill

```text
That usually means the billing code is too fragmented. You may want to consolidate some logic and define clearer module boundaries so a single billing action is easier to follow and maintain.
```

### With `improve-codebase-architecture`

```text
The friction is real: one billing action currently crosses validation, pricing, invoice creation, payment dispatch, and audit logging in separate shallow modules. That is a good candidate for deepening.

Candidate:
- Cluster: `BillingValidator`, `PriceCalculator`, `InvoiceFactory`, `ChargeCustomer`, `BillingAuditLogger`
- Why coupled: they co-own one business action but expose implementation seams to callers
- Dependency category: ports & adapters
- Test impact: replace tests on individual calculator/factory helpers with boundary tests on a single billing orchestration interface

Constraints any new interface must satisfy:
- accept one billing command from callers
- own sequencing, rollback rules, and audit emission
- depend on a payment port rather than hardcoded transport logic

If you want, next I can design 3 interface options for a deeper billing module.
```

## Example 3

### Prompt

```text
Design interface options for a deeper import module and recommend one.
```

### Without Skill

```text
One option is to create a service class for imports. Another is to use a coordinator. A third option is to keep helper classes but organize them better. I would probably choose the service class because it sounds simpler.
```

### With `improve-codebase-architecture`

```text
Option 1 - Minimal interface

Signature:
`ImportUsers.run(file, tenantId): ImportResult`

Usage:
`result = importUsers.run(file, tenantId)`

Hides:
- stream handling
- header validation
- row chunking
- batch dispatch
- status transitions

Dependency strategy:
- ports & adapters for queue dispatch and storage access

Trade-off:
- simplest caller experience, less extension surface

Option 2 - Flexible workflow interface

Signature:
`ImportWorkflow.validate(file)`
`ImportWorkflow.plan(file)`
`ImportWorkflow.execute(plan)`

Usage:
`plan = workflow.plan(file); workflow.execute(plan)`

Hides:
- parsing internals and execution mechanics, but exposes more lifecycle steps

Dependency strategy:
- ports & adapters

Trade-off:
- more extensible, but more surface area for callers

Option 3 - Caller-optimized command interface

Signature:
`ImportUsers.submit(command): ImportId`

Usage:
`importId = importUsers.submit({ file, tenantId, actorId })`

Hides:
- file streaming
- chunk sizing
- job graph creation
- progress initialization

Dependency strategy:
- ports & adapters with injected queue/storage ports

Trade-off:
- best fit for async systems, weaker fit for synchronous validation-only use cases

Recommendation:
Option 3 is strongest. It matches the dominant async import flow, keeps the caller trivial, and hides the most operational complexity behind one boundary.
```
