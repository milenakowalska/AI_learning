# Project setup

[Course notes](notes.md)

## Set up the project

Give the agent the project idea, stakeholder needs, and any known constraints. Draft the project constitution together in `specs/`.

- `mission.md` — why the project exists, who it serves, and its scope.
- `tech-stack.md` — technologies and engineering constraints.
- `roadmap.md` — what to build and in what order.

`AGENTS.md` can point the agent to these files. Review and commit the constitution before planning the first feature. [Course walkthrough](https://community.deeplearning.ai/t/course-summary-additional-walkthrough-material/891884)

> Read `README.md` for stakeholder input. Use your question tool to ask me about the mission, tech stack, and roadmap together before writing. Then draft `specs/mission.md`, `specs/tech-stack.md`, and `specs/roadmap.md`. Break the work into small, ordered phases.

## Greenfield and brownfield

- **Greenfield.** Start from scratch and develop the spec by talking through the idea with the agent.
- **Brownfield.** Start with an existing codebase. Document what already works and use the backlog to plan future changes. [GitHub Spec Kit guide](https://github.github.com/spec-kit/how-to/existing-projects.html)

In the course, the brownfield exercise starts with AgentClinic source code and no specs. The agent reads the README, inspects the code to identify frameworks and versions, and turns open items in `TODO.md` into roadmap phases. Review and commit the constitution, then use the usual feature loop.

> Read `README.md` and inspect the codebase. Document the current state, including who the project serves, what already works, and the actual stack and constraints. Look for planned work in `TODO.md`, the issue tracker, or existing product plans. Use your question tool to clarify the mission, tech stack, and roadmap together before writing anything. Then draft `specs/mission.md` and `specs/tech-stack.md` from what you found and put the remaining work in small, ordered phases in `specs/roadmap.md`.
