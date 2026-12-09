# APD Testing Policy

## Default testing policy

- All tests passing is mandatory
- Do not weaken, skip or delete an existing test or assertion to make it pass. Existing tests pass unmodified unless the Spec or Plan changes the behaviour they test. If a test is wrong, say so in the PR
- When the change can be exercised by running the app, run it and check the changed behaviour; tests alone miss what only shows when the app runs
- What to test and how is defined in the Spec's Test Strategy section and AC Coverage table. If there is a project-level setting (CLAUDE.md), follow it
- Criteria for evaluating test quality:
  - Do the tests cover the acceptance criteria?
  - Are there no token tests or assertions that verify nothing?
  - Are there tests for error cases and boundary conditions?

## Quality axes that cannot be verified automatically

Quality axes the AI cannot verify automatically, such as real-device-only behavior, external service integration and subjective human evaluation, are **checked by the human at the post-completion hands-on check**. This covers only what the AI could not exercise by running the app itself. For those AC, the Build side counts implementation plus documenting "How to try it" as completion.
