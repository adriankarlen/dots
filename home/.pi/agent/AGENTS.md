# Global Pi instructions

## Subagents

When `pi-subagents` is available, use a bounded subagent workflow for non-trivial implementation tasks:

1. Use `scout` when the codebase context is unclear.
2. Use `planner` or `oracle` for a concrete plan when the task needs design or broad changes.
3. Use one `worker` to implement and validate the approved scope.
4. Use fresh-context `reviewer` agents to inspect the resulting diff.
5. Use one `worker` to apply accepted findings and rerun focused validation.

Keep one writer active in a worktree at a time and cap the loop at 3 review rounds. Stop early when no worthwhile blocking or important findings remain. The parent remains responsible for scope, filtering findings, user decisions, and final verification.

Do not use subagents for small, direct tasks where the delegation overhead is greater than the work. If `pi-subagents` is unavailable, continue directly without it.
