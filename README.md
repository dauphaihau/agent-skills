# agent-skills

Personal collection of agent-agnostic skills. Works with any agent that supports the [skills standard](https://github.com/vercel-labs/skills) — Claude Code, Codex, Cursor, Windsurf, Cline, and more.

## Skills

### Backend

Backend API, service, and operational design skills.

- `design-api`: Design or refine backend APIs with clear contracts and operational semantics.
- `review-api-contract`: Review API contracts for clarity, compatibility, and consumer ergonomics.
- `backend-security-review`: Review backend services for security weaknesses and trust boundary failures.
- `auth-and-authorization`: Design and review identity, session, token, and permission flows.
- `database-schema-review`: Review schema design, constraints, indexes, and migration safety.
- `background-jobs`: Design and review workers, queues, schedulers, retries, and failure recovery.
- `observability-and-logging`: Improve logs, metrics, traces, and alerting quality.
- `performance-review`: Review backend codepaths for measurable latency and throughput bottlenecks.
- `integration-debug`: Debug backend integrations across APIs, queues, webhooks, and services.
- `idempotency-and-retries`: Design and review safe retry behavior, deduplication, and side-effect control.

### Product

Product planning, feature shaping, and maturity review skills.

- `prd`: Turn a conversation into a structured PRD.
- `new-feature`: Plan and implement a new feature end-to-end.
- `feature-ui-patterns`: Suggest UI patterns using product-grade and enterprise app conventions.
- `qa`: Run an interactive QA session and turn issues into durable reports.
- `feature-benchmark`: Compare a feature against patterns used by strong and mature products.
- `product-grade-review`: Review a feature for product-grade and enterprise expectations.
- `competitive-patterns`: Analyze how similar products typically handle a workflow.
- `gap-analysis`: Identify gaps between a current feature and mature product expectations.
- `requirements-spec`: Structure functional and non-functional requirements for a feature or system.

### System Design

Architecture, domain language, and decision documentation skills.

- `domain-model`: Stress-test a plan against your domain model and sharpen terminology.
- `ubiquitous-language`: Extract and harden a shared domain glossary.
- `architecture-decision-records`: Capture architectural decisions, tradeoffs, and consequences clearly.

### Design Patterns

Pattern selection, application, and review skills.

- `design-pattern-selection`: Select the right design pattern for a concrete problem and explain tradeoffs.
- `apply-design-pattern`: Apply a suitable design pattern to code with clear roles and boundaries.
- `review-design-pattern-usage`: Review whether pattern usage is appropriate, over-engineered, or misapplied.
- `refactor-to-pattern`: Refactor existing code toward a pattern when it solves real design pressure.

### Clean Code

Readability, duplication, and local complexity skills.

- `clean-code-review`: Review code for readability, maintainability, duplication, and avoidable complexity.
- `reduce-duplication`: Remove repeated logic and structure without premature abstraction.
- `simplify-code`: Reduce branching, nesting, indirection, and unnecessary flexibility.
- `readability-refactor`: Refactor working code to improve naming, flow, and local clarity.

### Design Principles

Structural design and dependency boundary skills.

- `design-principles-review`: Review structure through principles like SOLID, cohesion, and separation of concerns.
- `solid-review`: Review classes and modules with an explicit SOLID lens.
- `dependency-boundary-review`: Review coupling, dependency direction, and architecture boundaries.
- `ioc-and-injection`: Design and review inversion of control and dependency injection usage.

### Development

Implementation workflow, debugging, and refactoring skills.

- `tdd`: Test-driven development with a red-green-refactor loop.
- `debug`: Systematic debugging: reproduce, isolate, fix, verify.
- `refactor`: Improve structure without changing behavior.
- `big-picture`: Explain a code area at a higher level and show how it fits together.
- `improve-codebase-architecture`: Find architectural improvements and deepen shallow modules.

### Web

Frontend documentation, UX, layout, and UI quality skills.

- `feature-doc`: Write Markdown documentation for a web feature with scope, flows, UI states, and acceptance criteria.
- `ux-review`: Review a web UI for usability, clarity, friction, and interaction quality.
- `responsive-layout`: Build and refine web layouts that work reliably across screen sizes.
- `security-review`: Review web application code and UI flows for common security weaknesses.
- `consistent-ui`: Keep UI work consistent with the existing design system and patterns.
- `react-component-structure`: Structure React components with proportional file organization and nested component boundaries.

### Utilities

Small workflow and agent-behavior skills.

- `ask`: Answer any question without modifying files or code.
- `caveman`: Use ultra-compressed communication mode.
- `commit-group`: Analyze git changes and suggest logical commit groupings.
- `write-a-skill`: Create new agent skills with proper structure and bundled resources.

## Install

Use the [`skills`](https://github.com/vercel-labs/skills) package — it auto-detects your agent and routes to the right directory.

This repository stores installable skills under `skills/`.

**Install everything at once for the agents you actually want:**

```bash
npx skills add dauphaihau/agent-skills/skills -g -a codex -a claude-code -s '*' -y --full-depth
```

Use `--all` only when you really want all skills installed to all detected agents.

**Or add individual skills:**

```bash
npx skills add dauphaihau/agent-skills/skills/backend/design-api
npx skills add dauphaihau/agent-skills/skills/product/prd
npx skills add dauphaihau/agent-skills/skills/product/requirements-spec
# etc.
```

**From a local checkout of this repository:**

```bash
npx skills add ./skills -g -a codex -s '*' -y --full-depth
npx skills add ./skills -g -a codex -s commit-group -y --full-depth
```

The `skills` CLI will detect which agents are installed and prompt you to choose. Install paths by agent:

| Agent | Project | Global |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.codex/skills/` |
| Cline | `.cline/skills/` | `~/.cline/skills/` |
