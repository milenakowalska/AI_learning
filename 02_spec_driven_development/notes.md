# Spec-Driven Development with Coding Agents

In spec-driven development, the coding agent turns a written spec into source code. Verify the implementation against the spec. [Course](https://www.deeplearning.ai/courses/spec-driven-development-with-coding-agents)

Work with the agent like a skilled pair programmer. Explain what you want, make project decisions together, and review the code.

## Set up the project

Give the agent the project idea, stakeholder needs, and any existing code or constraints. Ask it to group its clarifying questions before drafting the constitution in three files under `specs/`. Review the drafts and resolve any open decisions before planning the first feature.

- `mission.md` — why the project exists, who it serves, and its scope.
- `tech-stack.md` — technologies and engineering constraints.
- `roadmap.md` — what to build and in what order.

`AGENTS.md` holds instructions for the coding agent and can point it to these files. [Course walkthrough](https://community.deeplearning.ai/t/course-summary-additional-walkthrough-material/891884)

## Prepare a feature

1. Pick the next phase in `specs/roadmap.md` and create a feature branch. Ask the agent to read `mission.md` and `tech-stack.md` and clarify the feature scope with you.
2. Have the agent draft three files in `specs/<date>-<feature-name>/`.
   - `requirements.md` — expected behavior, scope, decisions, and constraints.
   - `plan.md` — implementation steps in numbered task groups.
   - `validation.md` — checks that show the feature meets the requirements and is ready to merge.
3. Review `plan.md` against `requirements.md`. If any step misses a requirement or goes beyond the agreed scope, ask the agent to revise the plan before coding.
4. Have the agent implement the feature from the reviewed spec and plan. Run the checks in `validation.md` and review the result before merging.

## Greenfield and brownfield

- **Greenfield.** Start from scratch and develop the spec by iterating with the agent.
- **Brownfield.** Start with an existing codebase and develop the spec for the change with the agent, using the code as context. [GitHub Spec Kit guide](https://github.github.com/spec-kit/how-to/existing-projects.html)

## Vibe coding and spec-driven development

- **Vibe coding.** Start with a high-level prompt like “Create a button.” You get a result quickly and refine it through follow-up prompts.
- **Spec-driven development.** Agree on the intended behavior before implementation. A small spec edit can guide a large code change, and the updated spec gives you something to verify the result against.
- **Context decay.** Earlier decisions can be lost as a chat grows or a new session starts. A written spec reduces that risk by giving the agent a reference it can reread.
- **Intent fidelity.** Clear requirements and acceptance criteria make it more likely that the agent builds what you intended. [Course overview](https://www.deeplearning.ai/courses/spec-driven-development-with-coding-agents)
