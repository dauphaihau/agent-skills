# agent-skills

Personal collection of agent-agnostic skills. Works with any agent that supports the [skills standard](https://github.com/vercel-labs/skills) — Claude Code, Codex, Cursor, Windsurf, Cline, and more.

## Skills

### Product

| Skill | Description |
|---|---|
| `prd` | Turn a conversation into a structured PRD |
| `new-feature` | Plan and implement a new feature end-to-end |
| `qa` | Run an interactive QA session and turn issues into durable reports |

### Design

| Skill | Description |
|---|---|
| `domain-model` | Stress-test a plan against your domain model and sharpen terminology |
| `ubiquitous-language` | Extract and harden a shared domain glossary |
| `write-a-skill` | Create a new skill with proper structure and bundled resources |

### Development

| Skill | Description |
|---|---|
| `tdd` | Test-driven development with red-green-refactor loop |
| `debug` | Systematic debugging — reproduce, isolate, fix, verify |
| `refactor` | Improve structure without changing behavior |
| `big-picture` | Explain a code area at a higher level and show how it fits together |
| `improve-codebase-architecture` | Find architectural improvements and deepen shallow modules |
| `create-react-component` | Scaffold a new React component with tests and types |

### Utilities

| Skill | Description |
|---|---|
| `ask` | Answer any question without modifying files or code |
| `caveman` | Use ultra-compressed communication mode |
| `commit-group` | Analyze git changes and suggest logical commit groupings |

## Install

Use the [`skills`](https://github.com/vercel-labs/skills) package — it auto-detects your agent and routes to the right directory:

```bash
# Product
npx skills add dauphaihau/agent-skills/product/prd
npx skills add dauphaihau/agent-skills/product/new-feature
npx skills add dauphaihau/agent-skills/product/qa

# Development
npx skills add dauphaihau/agent-skills/development/tdd
npx skills add dauphaihau/agent-skills/development/debug
npx skills add dauphaihau/agent-skills/development/refactor
npx skills add dauphaihau/agent-skills/development/big-picture
npx skills add dauphaihau/agent-skills/development/improve-codebase-architecture
npx skills add dauphaihau/agent-skills/development/create-react-component

# Design
npx skills add dauphaihau/agent-skills/design/domain-model
npx skills add dauphaihau/agent-skills/design/ubiquitous-language
npx skills add dauphaihau/agent-skills/design/write-a-skill

# Utilities
npx skills add dauphaihau/agent-skills/utilities/ask
npx skills add dauphaihau/agent-skills/utilities/caveman
npx skills add dauphaihau/agent-skills/utilities/commit-group
```

The `skills` CLI will detect which agents are installed and prompt you to choose. Install paths by agent:

| Agent | Project | Global |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.codex/skills/` |
| Cline | `.cline/skills/` | `~/.cline/skills/` |

## Skill structure

Each skill is an agent-agnostic directory with a `SKILL.md` file, grouped by category at the repo root:

```
product/
├── prd/SKILL.md
├── new-feature/SKILL.md
└── qa/SKILL.md
design/
├── domain-model/SKILL.md
├── ubiquitous-language/SKILL.md
└── write-a-skill/SKILL.md
development/
├── tdd/SKILL.md
├── debug/SKILL.md
├── refactor/SKILL.md
├── big-picture/SKILL.md
├── improve-codebase-architecture/SKILL.md
└── create-react-component/SKILL.md
utilities/
├── ask/SKILL.md
├── caveman/SKILL.md
└── commit-group/SKILL.md
```
