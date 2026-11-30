# Switching agents

[Course notes](notes.md)

Keep the **what and why** in versioned specs. A new agent can read the same requirements, plan, and validation checks and pick up where the previous one left off.

| Standard or file | What it does |
| --- | --- |
| `AGENTS.md` | Gives coding agents instructions for working in the project. |
| Agent Skills | Package repeatable workflows and supporting files. |
| MCP (Model Context Protocol) | Connects the agent to external tools and data. |
| ACP (Agent Client Protocol) | Connects a coding agent to a client, such as an IDE. Both sides need to support ACP. |

## Course examples

- **Reuse a skill.** The instructor copied the feature-planning skill into Codex’s skill directory and ran it against the same project specs. When switching agents, check where the new agent looks for skills and whether it has access to the tools they use.
- **Switch agents in one editor.** The instructor used the ACP Registry in JetBrains to install and connect OpenCode alongside other agents. The registry helps clients find and set up compatible agents.

Choose an agent based on how well it handles your work. Benchmarks can help, but judge it on a real task from your project too.
