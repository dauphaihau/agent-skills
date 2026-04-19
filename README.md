# agent-skills

Personal collection of agent skills. Works with any agent that supports the [skills standard](https://github.com/vercel-labs/skills) — Claude Code, Codex, Cursor, Windsurf, Cline, and more.

## Skills

| Skill | Description |
|---|---|
| `tdd` | Test-driven development with red-green-refactor loop |
| `debug` | Systematic debugging — reproduce, isolate, fix, verify |
| `refactor` | Improve structure without changing behavior |
| `prd` | Turn a conversation into a structured PRD |
| `new-feature` | Plan and implement a new feature end-to-end |

## Install

Use the [`skills`](https://github.com/vercel-labs/skills) package — it auto-detects your agent and routes to the right directory:

```bash
npx skills add dauphaihau/agent-skills/tdd
npx skills add dauphaihau/agent-skills/debug
npx skills add dauphaihau/agent-skills/refactor
npx skills add dauphaihau/agent-skills/prd
npx skills add dauphaihau/agent-skills/new-feature
```

The `skills` CLI will detect which agents are installed and prompt you to choose. Install paths by agent:

| Agent | Project | Global |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.codex/skills/` |
| Cline | `.cline/skills/` | `~/.cline/skills/` |

## Skill structure

Each skill is a directory with a `SKILL.md` file:

```
skills/
├── tdd/SKILL.md
├── debug/SKILL.md
├── refactor/SKILL.md
├── prd/SKILL.md
└── new-feature/SKILL.md
```
