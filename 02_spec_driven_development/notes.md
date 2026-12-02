# Spec-Driven Development with Coding Agents

Spec-driven development means agreeing on what the software should do before the agent writes code. Work through open questions together and save the answers in a spec. After the agent builds the feature, use that same spec to check the result. [Course](https://www.deeplearning.ai/courses/spec-driven-development-with-coding-agents)

- [Project setup](project-setup.md) — draft the constitution for a new or existing project.
- [Feature workflow and MVP](feature-workflow.md) — plan, implement, validate, and merge.
- [Replanning](replanning.md) — reflect and revise the roadmap.
- [Agent skills](skills.md) — turn repeated prompts into reusable workflows.
- [Switching agents](switching-agents.md) — keep your workflow when changing agents or editors.

## Why write specs?

- **Vibe coding** gets you a quick result from a prompt like “Create a button.” You shape the result through follow-up prompts.
- **Spec-driven development** records what you want before coding. A small spec edit can guide a larger code change, and clear acceptance checks help you see whether the result matches your intent.
- **Earlier decisions can get lost.** In a long chat, the agent may miss an earlier decision. A new chat may have none of that history. Save decisions in the repo so the agent can read them again.

## Why make the workflow agent-agnostic?

An agent-agnostic workflow works with different coding agents. Keep the requirements, plan, validation checks, and key decisions in the repo so the next agent can pick up the work without a recap of the old chat.

For example, plan a feature in Codex, hand the same files to Claude Code to implement it, then use either agent to run the same checks. This makes handoffs easier and lets you switch tools without rebuilding your process. See [Switching agents](switching-agents.md) for skill folders and commands.
