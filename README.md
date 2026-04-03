# AgentRoutines

> A community spec for shareable, composable AI agent routines.  
> Companion standard to [AgentSkills](https://agentskills.io) / SKILL.md.

## What is an AgentRoutine?

**Skills** answer "how" — knowledge and capabilities an agent loads on demand.  
**Routines** answer "what, in what order, when" — named procedures an agent executes.

A routine is a reusable, named sequence of steps with a defined trigger, tools, and success criteria. Like a script your agent runs, not a tool it uses.

## The Hierarchy

```
Cron / Scheduler    → fires a trigger (dumb timer)
Heartbeat           → agent observes and alerts (reactive)
AgentRoutine        → agent executes a procedure (active)
```

## Folder Convention

Routines live in a `routines/` folder in the agent workspace. Each routine is a subfolder with a `ROUTINE.md` file:

```
routines/
├── morning-briefing/
│   └── ROUTINE.md
├── deploy/
│   └── ROUTINE.md
├── security-check/
│   └── ROUTINE.md
└── onboard-client/
    └── ROUTINE.md
```

## ROUTINE.md Format

```markdown
---
name: routine-name
description: One-line description shown in menus and discovery.
version: 1.0.0
trigger:
  type: manual | scheduled
  cron: "0 8 * * *"        # if scheduled (cron expression)
  timezone: Europe/Berlin   # optional
  also: manual (/command)   # optional manual override alias
tools:
  - exec
  - message
skills:
  - skill-name
agents:
  - agent-name              # optional: delegate to a specific agent
---

# Routine Name

Short description of what this routine does and when to use it.

## Steps

### 1. Step title
Instructions for this step. Can include:
- Shell commands to run
- Tools to call
- Conditions to check
- What to do with results

### 2. Next step
...

## Output Format

```
What the agent should deliver as output (message format, file, etc.)
```

## Success Criteria
- What "done" looks like
- Any assertions to verify

## Notes
Optional: edge cases, caveats, dependencies.
```

## Frontmatter Fields

| Field | Required | Description |
|---|---|---|
| `name` | ✅ | Unique identifier, kebab-case |
| `description` | ✅ | One-line summary for menus/discovery |
| `version` | ✅ | Semver (e.g. `1.0.0`) |
| `trigger.type` | ✅ | `manual` or `scheduled` |
| `trigger.cron` | if scheduled | Cron expression |
| `trigger.timezone` | optional | IANA timezone |
| `trigger.also` | optional | Manual alias command |
| `tools` | optional | Tools this routine uses |
| `skills` | optional | Skills this routine depends on |
| `agents` | optional | Named agents for delegation |

## Discovery

Agents implementing AgentRoutines expose a `/routines` command that:
1. Lists all available routines with name + description
2. Allows manual trigger of any routine
3. Shows scheduled routines and their next run time

## Composability

Routines can reference other routines in their steps. A routine can call `run <other-routine>` to chain procedures. Depth limit recommended (default: 3 levels) to prevent infinite loops.

## Compatibility

AgentRoutines is designed as a companion to the [AgentSkills spec](https://agentskills.io). The `ROUTINE.md` format mirrors `SKILL.md` intentionally — any agent that reads SKILL.md can read ROUTINE.md with minimal adaptation.

| Feature | SKILL.md | ROUTINE.md |
|---|---|---|
| Purpose | Knowledge / capability | Procedure / workflow |
| Trigger | On demand | On demand or scheduled |
| Content | Instructions (static) | Steps (sequential) |
| Output | Agent response | Structured delivery |

## Reference Implementations

- **MicroClaw** — [github.com/fabiopacifici-bot/microclaw](https://github.com/fabiopacifici-bot/microclaw) — local AI agent with native AgentRoutines support
- **OpenClaw** — [openclaw.ai](https://openclaw.ai) — agent platform (routines compatible via heartbeat/cron)

## Example Routines

See the `examples/` folder for ready-to-use routines:
- `morning-briefing` — daily digest + todos + services check
- `deploy` — diff → approve → commit → push
- `security-check` — ports, processes, connections, file integrity
- `weekly-recap` — 7-day summary, projects, ideas
- `end-of-session` — journal + git commits + mental map update
- `onboard-client` — research → proposal → legal → contact plan

## Contributing

Contributions welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

Community routines: open a PR to add your routine to `examples/`.

## License

MIT
