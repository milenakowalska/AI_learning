# Feature workflow and MVP

[Course notes](notes.md)

## Prepare a feature

**One prompt for steps 1 and 2**

> Find the next phase in `specs/roadmap.md` and create a feature branch. Read `specs/mission.md` and `specs/tech-stack.md`, then ask me about the feature scope. Once we agree, create `specs/<date>-<feature-name>/` with `requirements.md` for scope and decisions, `plan.md` for numbered task groups, and `validation.md` for checks to run before merging.

1. **Choose the feature and clarify scope.**

   > Find the next phase in `specs/roadmap.md` and create a feature branch. Read `specs/mission.md` and `specs/tech-stack.md`. Ask me about scope and open decisions before drafting the spec.

2. **Draft the feature spec.**
   - `requirements.md` — expected behavior, scope, decisions, and constraints.
   - `plan.md` — implementation steps in numbered task groups.
   - `validation.md` — checks that show the feature meets the requirements and is ready to merge.

   > Create `specs/<date>-<feature-name>/` and draft `requirements.md`, `plan.md`, and `validation.md` based on our decisions. Number the task groups in `plan.md` and make the validation checks concrete.

3. **Review the plan before coding.** Check the plan against the requirements and scope.

   > Task group 2 goes beyond the scope in `requirements.md`. Revise `plan.md` to match the agreed scope, then show me what changed before starting implementation.

4. **Finalize and commit the feature spec.** Keep the three files in sync and commit them before coding.

   > Update `requirements.md` to reflect this decision. Adjust `plan.md` and `validation.md` where it affects them, then show me the diff. Once I’ve reviewed it, commit the feature spec.

5. **Implement from the reviewed plan.** For a large feature, review the first task group before continuing.

   > Read the reviewed feature spec and check the current branch. Implement the remaining task groups in `plan.md` in order. Flag any blocker or decision that changes the agreed scope.

6. **Validate before merging.** Run the checks, try the main user flow, and inspect risky changes.

   > Run the checks in `validation.md`. Report what passed, what failed, and what needs manual verification.

   - **The implementation misses a requirement.** Ask the agent to fix it and rerun the validation checks. Update `plan.md` if the fix changes the planned approach.
   - **You want different behavior.** Update `requirements.md` first. Revise `plan.md` and `validation.md` as needed, then ask the agent to implement the change and rerun the checks.

   Read or debug a test to understand the change. Capture recurring preferences in the specs. For large changes, consider a second review with subagents.

7. **Close the feature.** Commit the validated changes, update and commit the changelog, then merge the branch.

## Plan the MVP

Adapt the feature planning prompt to review the whole roadmap and agree on what belongs in the MVP. Use the same three spec files.

> Review all features in `specs/roadmap.md` alongside `specs/mission.md` and `specs/tech-stack.md`. Ask me which remaining features and scope decisions are needed for the MVP. Once we agree, create `specs/<date>-mvp/` with `requirements.md` for scope, decisions, and context, `plan.md` for numbered task groups, and `validation.md` for checks that show the MVP is ready to merge.

- **Before building.** Tackle the rest of the roadmap in one pass only if the constitution and existing feature specs are clear and you can review the resulting changes. Review the MVP drafts for assumptions, then commit the spec before implementation.
- **After building.** Run the app and treat the demo as a test of the specs. Ask the agent to identify gaps or ambiguities that led to unexpected behavior. Share the findings with stakeholders, use them to replan, then decide whether to merge or archive the MVP branch.
