---
name: go
description: >
  Starts Build for an approved Spec. By default builds right away in
  the current session, using the Spec's Acceptance Criteria as the
  completion checklist; optionally assembles a /goal condition for a
  long unattended run. Use when the user approves a Spec and asks to
  implement it ("この方向で実装して", "実装を開始", "ビルドを開始"),
  or runs /apd:go. If neither a Spec nor an approved Plan covers the
  work, do not build — go to apd:spec or apd:plan first.
argument-hint: "<spec-file or issue#>"
---

# APD Go — Build for an approved Spec

## Always

- Do not Build if there is neither a Spec covering the work (`docs/apd/spec-*.md`) nor a Plan approved in this conversation. Go to `apd:spec` for a Spec, or `apd:plan` if a Plan is enough. Build an approved Plan following the `apd:plan` steps
- By default, Build in this session. State the completion condition briefly in the conversation (the full AC checklist goes in the draft PR), then implement, test and open the PR. The approval already covers the implementation, so do not stop to confirm an approach the Spec leaves to you, or to report a first failing test: decide, fix and continue. The stops that remain are listed under Constraints
- Build with `/goal` only when the user wants a long unattended run. Steps: [goal.md](goal.md)
- For decisions not in the Spec, follow what the Spec and `decisions.md` have already settled, or record them in the PR for the hands-on check after completion. Do not ask the user during implementation
- Report Build as complete when every item of the completion condition is met, the PR is ready and its CI is green
- Write the PR description (including "How to try it") and any issues in the user's language (APD's Language rule)

## 1. Identify the target Spec

Use the argument if given. Otherwise, present candidates from `docs/apd/spec-*.md`.

## 2. Read the Spec

Read the whole Spec and `docs/apd/design.md`, and pick out: AC IDs and Given/When/Then, the test types in AC Coverage, whether there are Deliverable Previews (`${CLAUDE_PLUGIN_ROOT}/skills/spec/previews.md`), `decision_refs`, and delegated non-functional requirements (`/security-review` etc.). Decide how to run tests by looking at the project.

If you find any of the following, report it as a warning before Build and wait for the user's decision:

- A decision referenced in `decision_refs` is missing from `docs/apd/decisions.md`
- Deliverable Previews are listed but the deliverables do not exist

## 3. Assemble the completion condition

Quote the Spec's wording, and write it so it can be judged from evidence put in the conversation (do not use abstract phrases like "with good quality").

**Acceptance criteria**
- List every AC in the Spec with its ID and a summary of its Given/When/Then

**Verification** (once, on the finished work; do not add a review step after each stage)
- Automated tests pass and tests exist as per the AC Coverage policy. Existing tests pass unmodified, unless the Spec changes the behaviour they test. Do not weaken, skip or delete a test or an assertion to make it pass; if a test is wrong, say so in the PR
- If the change can be exercised by running the app, run it and check the changed behaviour (the project's `verify` skill, or the bundled `/verify` or `/run`, when present). Tests alone miss what only shows when the app runs. What cannot be exercised this way goes to "How to try it"
- Spec check: check each AC against the Spec and Design, and put "OK / deviation / not implemented" with evidence (file:line, test name or command output) in the conversation. Fix deviations and unimplemented items
- Independent review: before marking the PR ready, run the bundled `code-review` skill once on the diff, with the Spec as the stated intent. The author of a change tends to grade it generously, so this pass is done by a reviewer that has not seen the conversation. Fix the findings that affect correctness and leave style aside. One pass is enough; do not stack further reviewers on top
- Results of running delegated non-functional requirements are OK
- Put test run logs, the changes, and the results of checking deliverables in the conversation

**Handoff**
- At the start of Build, create the branch, push the first commit and open a draft PR whose body holds a reference to the Spec and the AC list as a checklist. Tick each AC as it passes. The PR keeps the completion condition and the progress outside the conversation, where a long session may lose them. Where a PR cannot be opened (no remote, no tool for the project's host), keep the checklist in the conversation
- When the work is finished, add "How to try it" to the PR body: steps for a person to verify each AC hands-on on a real device. Add "Problems met during Build" when there were any: environment problems (a missing file, a credential that did not work, a tool that failed), decisions the Spec did not cover and how you resolved them, tests you believe are wrong. Then mark the PR ready
- For AC that cannot be verified automatically (real-device only, external services, subjective evaluation), treat implementation plus the "How to try it" entry as complete, and state so explicitly
- After marking the PR ready, check its CI. Fix failures and push until it is green
- If a PR was opened, mention once in the completion report that the user can type `/steward` (or `/ship`, which also reviews) to have later CI failures, review comments and conflicts handled. Only the user can start these; merging stays with the user

**Constraints**
- Do not add business rules not in the Spec or refactoring outside the Spec's scope. Follow the decisions in `decisions.md`
- Do not carry out an operation that is hard to undo and that the Spec does not cover (a schema or data migration, publishing or releasing, deleting data). Leave it out and list it under "Problems met during Build" with your recommendation
- If the same check (a test, CI job, Spec check item or review finding) still fails after three rounds of fixes, stop: leave the work in the draft PR, report what fails and what you tried, and defer to the user
- A project's own review rules, required reviewers and branch protection stay in force. APD's checks do not replace them

## 4. Build

Build in this session by default. Delegate to subagents only when the Build splits into parts that are independent and large enough to pay for the hand-off; delegating a task does not improve the answer by itself. Subagents that modify files run with `isolation: "worktree"`. An isolated worktree starts from the repository's default branch, not from the Build branch, unless the `worktree.baseRef` setting is `"head"`, so merge each subagent's result into the Build branch before the Spec check. Permission modes, and the other ways to run work in parallel (agent teams, dynamic workflows, `/batch`): [running.md](running.md).
