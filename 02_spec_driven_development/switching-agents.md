# Switching agents

[Course notes](notes.md)

| What to carry over | How |
| --- | --- |
| Specs and project rules | Point the new agent to the same `specs/` files and `AGENTS.md`. |
| Skills | Copy the skill folder, including `SKILL.md` and any supporting files, to a folder the new agent reads. |
| External tools | If the skill calls an MCP tool, set up that connection in the new agent. |
| Editor integration | ACP connects compatible agents and editors. The course used the ACP Registry to add OpenCode to JetBrains. |

## Where to put a skill

| Agent | Project skill | Personal skill across projects | Invoke |
| --- | --- | --- | --- |
| Codex | `.agents/skills/plan-feature/SKILL.md` | `~/.agents/skills/plan-feature/SKILL.md` | `$plan-feature` |
| Claude Code | `.claude/skills/plan-feature/SKILL.md` | `~/.claude/skills/plan-feature/SKILL.md` | `/plan-feature` |

Project paths are relative to the repo root. Personal paths start in your home folder. [Codex skills guide](https://learn.chatgpt.com/docs/build-skills) · [Claude Code skills guide](https://code.claude.com/docs/en/skills)
