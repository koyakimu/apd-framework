# APD Git Strategy

## Branch strategy

Work on each cycle in a dedicated branch. One of the following names is recommended:

- With an issue: `feat/{issue#}-{slug}` / `fix/{issue#}-{slug}` / `chore/{slug}`
- Without an issue: `{type}/{slug}` (type is feat / fix / chore / refactor etc.)

Create it from the repository's default branch, open the PR as a draft when Build starts, and merge via that PR when the cycle is complete.

## Parallel execution and worktrees

When running multiple tasks in parallel in the Build phase, use git worktrees: launch the Claude Code subagents that modify files with `isolation: "worktree"`. An isolated worktree starts from the repository's default branch, not from the cycle branch, unless the `worktree.baseRef` setting is `"head"`; merge each subagent's result into the cycle branch before checking the whole.

For small cycles that do not need parallelization, you may work directly on the branch without creating a worktree.

## Commit conventions

- Commit messages follow Conventional Commits (`feat:`, `fix:`, `refactor:` etc.)
- Include the related Spec ID / issue number in the body or footer (e.g. `Refs: spec-42 / Closes: #42`)
- 1 task = 1 or more commits (commit in meaningful units)
