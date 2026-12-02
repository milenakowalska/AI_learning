# Replanning

[Course notes](notes.md)

After validating a feature, decide what should change before you start the next one.

- **Roadmap.** Check if the next item still makes sense. Reorder, drop, or combine related work.
- **Project decisions.** Use a replanning branch to update the constitution, affected specs, and code together. For example, record mobile-first design, make small layout fixes now, and schedule a larger redesign on the roadmap.
- **Workflow.** Turn repeatable work into a skill. For example, create a dated `CHANGELOG.md` from Git history, then update it before each merge. See [Agent skills](skills.md).

## Example prompts

> Review `specs/roadmap.md` against the current project goals. Suggest which tasks to keep, reorder, drop, or combine, and briefly explain why.

> Create a replanning branch. Record Vitest in `specs/tech-stack.md`, add the dependency and a `test` script in `package.json`, and update the affected feature validation specs.

> Write a Vitest test for one behavior we already validated manually. Run `npm test` and report the result.
