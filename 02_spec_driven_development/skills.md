# Agent skills

[Course notes](notes.md)

Turn a repeated prompt into a skill. Examples include drafting feature specs, updating the changelog, and running tests, linting, and formatting checks. Review what the skill produces.

1. **Create it.** Ask the agent to write `SKILL.md` or use the built-in creator.

   > Use `$skill-creator` to turn my feature-planning prompt into a skill called `plan-feature`. Ask me about any missing decisions, then put it in `.agents/skills/plan-feature/SKILL.md`.

2. **Review it.** `SKILL.md` starts with a YAML header containing `name` and `description`. Below that, write the steps, the files to read, what to produce, and when to pause for review. Keep team skills in the repo under `.agents/skills/`. For personal reuse across repos, Codex supports `~/.agents/skills/`. [Codex skills guide](https://learn.chatgpt.com/docs/build-skills)
3. **Invoke it.** Name it explicitly in the prompt and pass in the details for this run. The agent can also select a skill based on its description. If you want manual invocation only in Codex, ask the creator to set `allow_implicit_invocation: false`. [Codex skills guide](https://learn.chatgpt.com/docs/build-skills)

   > Use `$plan-feature` for the next item in `specs/roadmap.md`.

A skill describes the workflow. A CLI or MCP server can supply external data, such as library docs through Context7. Spec Kit and OpenSpec offer existing workflows you can adapt. If you explore an idea mid-feature, save the findings in a research backlog and link to them from the roadmap if you decide to pursue it.
