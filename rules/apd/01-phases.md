# APD Phase Definitions

## Phases

```
Intent ── human + AI dialogue
  Deliverable: Design (north star)

Spec ── AI drafts + human reviews
  Deliverable: Spec (AC + verification approach + deliverable preview description) + Decision Records

Plan ── AI drafts + human reviews (changes that do not get a Spec)
  Deliverable: a design presented in the conversation and, once approved, kept at the top of the draft PR body (goal, approach, alternatives, verification method)

Build ── AI autonomous (runs autonomously to completion; does not stop midway during implementation)
  Deliverable: implementation + all tests passing + PR (opened as a draft at the start, with how-to-try written and CI green at the end)
  → On approval, implement right there in auto mode (`/goal` for long unattended runs). See "Build does not stop midway"

PR follow-up ── optional, started by the human
  Later CI failures, review comments and conflicts: `/steward` or `/ship` (only the user can start them)

Post-completion hands-on check ── human
  The human tries it on a real device following the PR's "How to try it", makes the acceptance decision and merges
  If there are discrepancies, do not send it back; move to the next cycle (fix Spec → Build)
```

## Where the human is involved
- **Intent**: decide the intent
- **Spec / Plan**: approve the design from a one-screen summary in the conversation (what will change, what is left out, the decisions needed); the human is not expected to open the Spec files
- **Post-completion hands-on check**: confirm the working deliverable matches the intent

## Build convergence

Build convergence is judged against the completion condition that `/apd:go` assembles (the Spec's AC, tests passing, Handoff written in the PR): the build AI checks each AC with evidence, one review pass by a reviewer that has not seen the conversation (the bundled `code-review` skill) runs on the finished diff, and the build AI fixes the gaps autonomously. When building with `/goal`, the evaluator judges whether the same condition is met at the end of each turn. The following notes apply mainly when using `/goal`:

- **The evaluator does not call tools.** Claude must surface test run logs, the PR diff and the implementation into the conversation within the turn
- **Turns with background work are skipped for evaluation.** If a turn ends while a subagent or background shell is still running, that turn is not evaluated; the judgement happens at the end of the next turn with no background work. In a parallelized Build, convergence may appear delayed, but this is not abnormal
- If the same check still fails after three rounds of fixes, stop and report, leaving the work in the draft PR
- For AC the AI cannot verify automatically (real-device only, subjective human evaluation, etc.), the implementation plus documenting "How to try it" counts as completion on the Build side (the actual judgement is left to the post-completion hands-on check)

## Build does not stop midway

Do not escalate during implementation. When a decision not covered by the Spec is needed, such as a new business rule or a change to an external interface, either **raise it in the Spec up front** (confirmed by the human in the Spec phase) or **notice it at the post-completion hands-on check and fix the Spec in the next cycle**. An operation that is hard to undo and that the Spec does not cover (a schema or data migration, publishing, deleting data) is left out and listed in the PR, not carried out. The human may still interrupt and redirect at any time; treat a redirect as a change to the Spec or Plan.

**Build runs in auto mode (convention).** Interactive sessions start in auto mode unless a setting says otherwise. In manual mode, every unpermitted tool call requires human confirmation, so "Build does not stop midway" cannot hold. `/goal` also automates only turn continuation; permission for tool calls remains the job of the permission mode. Switch to auto mode with Shift+Tab, `--permission-mode auto` at startup, or `permissions.defaultMode` in user settings. It cannot be forced from project settings or plugins, so when `/apd:go` uses `/goal`, prompt the user to check right before pasting it.

Even in auto mode, some stops remain: after the classifier blocks 3 times in a row or 20 times in total it falls back to normal prompts, and operations matching `permissions.ask` always require confirmation. Treat these as expected stops and do not try to work around them in the condition. In environments where auto mode is unavailable (disabled by organization settings, model requirements not met), the human stays alongside on the assumption that Build will stop at permission prompts.

## Parallel execution

To run multiple tasks in parallel, use the following Claude Code features:
- **subagent**: delegate side tasks within a single session (file isolation possible with `isolation: "worktree"`)
- **agent teams** (experimental): a leader + teammates coordinating multiple sessions. Disabled by default; requires `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. The shared task list is used only in sessions that have the task-tracking tools (`TaskCreate` etc.; not provided by default on current models); otherwise they coordinate via messages. Teammates' permission prompts appear in the leader session, so this fits poorly with the Build phase's "does not stop midway" premise. While it is enabled, a subagent that Claude gives a name launches as a teammate (calls that pass `isolation` stay subagents), so leave it off unless a team is wanted
- **dynamic workflows**: large fan-out where a JavaScript script holds the plan. Suited to audits, bulk migrations and cross-verification. Up to 1,000 agents per run with 16 running concurrently by default (`CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` changes the limit), and no user input is accepted mid-run (a run pauses only for agents' permission prompts or a usage-limit wait). At launch, manual / accept edits mode shows an approval prompt every time (auto mode only the first time)
- **`/batch`**: splits a large change across 5–30 worktree-isolated subagents, each of which implements, runs tests and opens a PR or reports what happened (requires a git repository or a `WorktreeCreate` hook; stops once after decomposition to ask for approval of the plan)

APD does not force any of these choices. Build in one session by default; the leader delegates when the Build splits into independent parts large enough to pay for the hand-off.
