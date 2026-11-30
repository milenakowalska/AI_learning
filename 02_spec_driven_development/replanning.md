# Replanning

[Course notes](notes.md)

## Reflect and replan

After validating a feature, review what you learned before starting the next one. Use a separate branch for constitution changes so Git tracks the decisions. Update affected specs and code together.

Record new project-wide decisions, such as using mobile-first responsive design, in the constitution. Implement small changes during replanning and add larger changes to `specs/roadmap.md` as future feature work.

Review the roadmap after replanning. Check whether the remaining tasks still support the project goals and whether the features are grouped and ordered sensibly. Combine related features when they make one coherent piece of work.

> Review `specs/roadmap.md` against the current project goals. Suggest which tasks to keep, reorder, drop, or combine, and briefly explain why.

> Create a replanning branch. Record Vitest in `specs/tech-stack.md`, add the dependency and a `test` script in `package.json`, and update the affected feature validation specs.

> Write a Vitest test for one behavior we already validated manually. Run `npm test` and report the result.

Review diffs in small batches and commit each coherent change. Use the debugger if you need to see what a test actually exercises. Merge the replanning branch after review.

### Changelog example

Keep `CHANGELOG.md` at the project root with dated headings and short bullets. If it’s missing, start from Git history. Invoke the skill manually before merging. Reuse it across projects that share this convention, or keep it project-local when the team has its own format or release rules.
