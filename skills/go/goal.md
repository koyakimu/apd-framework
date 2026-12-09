# Building with `/goal`

Use only when the user wants a long unattended run. `/goal` is a Claude Code feature that keeps taking turns until a condition is met; an evaluator judges completion at the end of each turn. Only the user can send a slash command, so leave sending it to the user.

## Steps

1. Condense "3. Assemble the completion condition" from SKILL.md to within 4,000 characters to form the condition. State the time or turns actually available and whether to finish quickly or use what is available. A limit that is too small for the task makes the run stop early, so do not put in a tight number as a precaution; the limit is a backstop against a runaway loop
2. Give the user the condition and the text to send it with `/goal`. Also tell them:
   - Check that the status bar shows `⏵⏵ auto mode on` before pasting. Interactive sessions start in auto mode unless a `permissions.defaultMode` setting or `disableAutoMode` says otherwise; `⏸ manual mode on` means Manual, and Shift+Tab switches. `/goal` does not change the permission mode, so in Manual it will stop at permission prompts
   - Even in auto mode, it stops on repeated classifier blocks (3 in a row or 20 in total), on `permissions.ask`, and when auto mode's safety check cannot run and it asks instead. For a run nobody watches, the user-level setting `permissions.denyInsteadOfPrompting` turns those prompts into denials so the turn continues; that is the user's choice to make, not something to set for them
   - Keep a copy of the condition text. The goal is cleared, with a line starting `Goal cleared after an unrecoverable error`, when Claude Code manages its own credentials and authentication fails, when credits run out, on a context overflow that cannot be resolved, when the model is unavailable, or when the disk is too full to renew the login; fix the cause and paste it again. After other failures the goal stays: Claude Code retries up to three times or shows `Goal paused` with the cause (rate limit, usage limit), and resumes on the next message
3. Keep the AC checklist in the draft PR body and tick each AC as it passes, committing as you go, so that progress survives outside the conversation
4. If parallelization is needed, also mention agent teams, dynamic workflows, and `/batch` as options besides subagents ([running.md](running.md))

## How the evaluator judges

- The evaluator calls no tools and judges only from information in the conversation. Put test run logs, the changes, and the PR in the conversation
- If a turn ends while subagents or background shells are still running, that turn is not evaluated; judgement happens on the next turn with no background work

## Troubleshooting

| Symptom | Fix |
|---|---|
| The evaluator keeps returning no | The condition is abstract. Make it concrete by quoting the AC wording. `/goal` with no argument shows the evaluator's latest reason |
| The goal ended with a failed entry | The evaluator judged the condition impossible and cleared it. Make it achievable (for example, move AC that cannot be verified automatically to "How to try it") and set it again |
| The run stopped early with work left | The stated limit was too small, or none was visible. State the time actually available |
| High token consumption | State a time or turn limit as a backstop |
| Stops at permission prompts | It was pasted in Manual mode. Switch to auto mode with Shift+Tab. The goal remains, so no need to paste again |
| Stops after a run of turns with no tool use | Claude Code stops the loop and returns control. The goal remains, and evaluation resumes on the next prompt |
| `/goal` is unavailable | Check the Claude Code version, workspace trust, `disableAllHooks`, and `allowManagedHooksOnly` in managed settings |
