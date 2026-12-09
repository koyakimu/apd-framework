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

Build is complete when the completion condition that `/apd:go` assembles is met: every AC of the Spec checked with evidence, tests passing, the app run where it can be, one review of the finished diff by a reviewer that has not seen the conversation, "How to try it" written in the PR, and CI green. The build AI fixes the gaps itself. If the same check still fails after three rounds of fixes, it stops and reports, leaving the work in the draft PR. For AC the AI cannot verify (real-device only, subjective evaluation), implementation plus the "How to try it" entry counts as complete on the Build side.

## Build does not stop midway

Do not escalate during implementation. When a decision not covered by the Spec is needed, such as a new business rule or a change to an external interface, either **raise it in the Spec up front** (confirmed by the human in the Spec phase) or **notice it at the post-completion hands-on check and fix the Spec in the next cycle**. An operation that is hard to undo and that the Spec does not cover (a schema or data migration, publishing, deleting data) is left out and listed in the PR, not carried out. The human may still interrupt and redirect at any time; treat a redirect as a change to the Spec or Plan.

Build runs in auto mode, because in manual mode every unpermitted tool call waits for the human. Build runs in one session by default and delegates only when it splits into independent parts. The details (permission modes, `/goal`, subagents, agent teams, dynamic workflows, `/batch`) are in the `apd:go` skill, which loads when Build starts.
