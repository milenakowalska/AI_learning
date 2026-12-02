# Project setup

[Course notes](notes.md)

## Set up the project

Give the agent the project idea, stakeholder needs, and any known constraints. Draft the project constitution together in `specs/`.

- `mission.md` — why the project exists, who it serves, and its scope.
- `tech-stack.md` — technologies and engineering constraints.
- `roadmap.md` — what to build and in what order.

`AGENTS.md` can point the agent to these files. Review and commit the constitution before planning the first feature.

The course names all three files, describes the roadmap, and asks grouped questions before writing. It adds details such as the target audience and SQLite in follow-up prompts. This version spells out what each file should contain.

> Read `README.md` for stakeholder input. Use your question tool to ask about all three files together before writing. Then draft `specs/mission.md` with the project’s purpose, audience, and scope, `specs/tech-stack.md` with agreed technologies and constraints, and `specs/roadmap.md` with the work in small, ordered phases.

## Greenfield and brownfield

- **Greenfield.** Start from scratch and develop the spec by talking through the idea with the agent.
- **Brownfield.** Start with an existing codebase. Document what already works and use the backlog to plan future changes. [GitHub Spec Kit guide](https://github.github.com/spec-kit/how-to/existing-projects.html)

In the course, the brownfield exercise starts with AgentClinic source code and no specs. The agent reads the README, inspects the code to identify frameworks and versions, and turns open items in `TODO.md` into roadmap phases. Review and commit the constitution, then use the usual feature loop.

> Read `README.md` for stakeholder input, inspect the codebase, and use `TODO.md` to identify remaining work. Before writing, ask me together about the mission, target audience, and gaps in the tech stack. Then draft `specs/mission.md` with the project’s purpose, audience, and current scope, `specs/tech-stack.md` with the frameworks, versions, and constraints in use, and `specs/roadmap.md` with the remaining work in small, ordered phases.
