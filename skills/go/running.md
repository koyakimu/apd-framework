# Running Build: permission mode and parallel work

Reference for `apd:go`. Read the part you need.

## Permission mode

**Build runs in auto mode (convention).** Interactive sessions start in auto mode unless a setting says otherwise. In manual mode, every unpermitted tool call requires human confirmation, so "Build does not stop midway" cannot hold. `/goal` also automates only turn continuation; permission for tool calls remains the job of the permission mode. Switch to auto mode with Shift+Tab, `--permission-mode auto` at startup, or `permissions.defaultMode` in user settings. It cannot be forced from project settings or plugins, so when `/apd:go` uses `/goal`, prompt the user to check right before pasting it.

Even in auto mode, some stops remain: after the classifier blocks 3 times in a row or 20 times in total it falls back to normal prompts, and operations matching `permissions.ask` always require confirmation. Treat these as expected stops and do not try to work around them in the condition. In environments where auto mode is unavailable (disabled by organization settings, model requirements not met), the human stays alongside on the assumption that Build will stop at permission prompts.

## Parallel execution

To run multiple tasks in parallel, use the following Claude Code features:
- **subagent**: delegate side tasks within a single session (file isolation possible with `isolation: "worktree"`)
- **agent teams** (experimental): a leader + teammates coordinating multiple sessions. Disabled by default; requires `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. The shared task list is used only in sessions that have the task-tracking tools (`TaskCreate` etc.; not provided by default on current models); otherwise they coordinate via messages. Teammates' permission prompts appear in the leader session, so this fits poorly with the Build phase's "does not stop midway" premise. While it is enabled, a subagent that Claude gives a name launches as a teammate (calls that pass `isolation` stay subagents), so leave it off unless a team is wanted
- **dynamic workflows**: large fan-out where a JavaScript script holds the plan. Suited to audits, bulk migrations and cross-verification. Up to 1,000 agents per run with 16 running concurrently by default (`CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` changes the limit), and no user input is accepted mid-run (a run pauses only for agents' permission prompts or a usage-limit wait). At launch, manual / accept edits mode shows an approval prompt every time (auto mode only the first time)
- **`/batch`**: splits a large change across 5–30 worktree-isolated subagents, each of which implements, runs tests and opens a PR or reports what happened (requires a git repository or a `WorktreeCreate` hook; stops once after decomposition to ask for approval of the plan)

APD does not force any of these choices. Build in one session by default; the leader delegates when the Build splits into independent parts large enough to pay for the hand-off.
