# Spec-Driven Development with Coding Agents

Write down what you want, work through decisions with the agent, and verify the code against the spec. Treat the agent like a skilled pair programmer. [Course](https://www.deeplearning.ai/courses/spec-driven-development-with-coding-agents)

- [Project setup](project-setup.md) — draft the constitution for a new or existing project.
- [Feature workflow and MVP](feature-workflow.md) — plan, implement, validate, and merge.
- [Replanning](replanning.md) — reflect and revise the roadmap.
- [Agent skills](skills.md) — turn repeated prompts into reusable workflows.
- [Switching agents](switching-agents.md) — keep your workflow when changing agents or editors.

## Why write specs?

- **Vibe coding** gets you a quick result from a prompt like “Create a button.” You shape the result through follow-up prompts.
- **Spec-driven development** records what you want before coding. A small spec edit can guide a larger code change, and clear acceptance checks help you see whether the result matches your intent.
- **Context decay** happens when earlier decisions get lost in a long chat or a new session. A written spec gives the agent a reference it can reread.
- **Agent-agnostic workflows** work with different coding agents. For example, you can plan in Codex and hand the same spec files to another agent to implement.
