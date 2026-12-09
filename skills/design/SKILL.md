---
name: design
description: >
  Creates the product Design document (the north star) through
  interactive dialogue. Writes to `docs/apd/design.md`. Use before
  writing any code when the user asks to build a new product or app,
  or to change a product's direction, and `docs/apd/design.md` does
  not exist yet, even if the user did not ask for a design. Also use
  when the user asks to create a design document, design a product,
  or run /apd:design ("Design 文書を作成", "プロダクトを設計").
---

# APD Design — Creating the Design document through dialogue

Create the product's Design document (the north star) through a few rounds of dialogue with the user.

## Always

- Do not write code until the Design is approved
- Once approved, proceed straight to the Spec following the `apd:spec` steps. Do not ask the user to type a command
- Do not include the tech stack or implementation approach in the Design. If the user brings them up, tell them "I'll handle that as technology selection in the Spec"
- Converse and write documents in the user's language; keep the templates' section names, IDs and frontmatter keys as they are (APD's Language rule)

## How to run the dialogue

### 1. Gather requirements

Listen to the product idea and ask about anything unclear.

### 2. Draft generation

Generate the full Design document draft in one go, in the following Amazon PR/FAQ format:

1. **Who (who it is for)**: target user persona, problem, context
2. **Why (why now)**: market opportunity, rationale for the timing, limits of existing solutions
3. **What (what it can do)**: features and experience described from the user's point of view (no technical service names or architecture)
4. **What Not (what it will not do)**: explicit out-of-scope items. Eliminate ambiguous boundaries (write them as product scope, not technical constraints)
5. **FAQ**: anticipated questions and answers. Include stakeholder, user, and engineer viewpoints (no technical implementation details; write from a product and operations perspective)
6. **Success Criteria**: quantitative and qualitative success metrics

### 3. State confidence

For each section, state the following:

- **Confident** — content clearly derived from the user's input
- **Filled in by inference (needs confirmation)** — content unclear from the user's input that the AI filled in
- **Moved to the Spec phase** — technology selection information the user provided that is outside the Design document's scope and will be handled in the Spec phase (only if any)

### 4. Feedback loop

Revise based on the user's feedback. Converge within a few rounds.

## Recording ToDos

If the dialogue produces "ideas outside this Design's scope that should be considered in the future", record them. If the project has an issue tracker (the one CLAUDE.md or the user names; otherwise GitHub issues when `origin` is on GitHub and `gh` is installed), file them there (e.g. `gh issue create`). If it does not, append them to `docs/apd/todo.md`. Do not include them in the Design document itself.

## Constraints

- Use the template's sections (Who / Why / What / What Not / FAQ / Success Criteria) and add none of your own, such as hosting setup or technical architecture: `apd:spec` reads the Design by these section names, and technology belongs to the Spec
- What Not is what keeps a Build from growing. List every boundary a reader could plausibly assume is included; a product of ordinary size has five or more, but do not pad a small one to reach a number
- The FAQ answers what a stakeholder, a user and an engineer would each ask before agreeing to build this. Ten or so questions is typical; leave out questions nobody would ask
- Success Criteria include at least one metric that can be measured, so that "did it work" has an answer later

## Output

Write the Design document to `docs/apd/design.md`, following `${CLAUDE_PLUGIN_ROOT}/templates/design.md` (Markdown with YAML frontmatter). If CLAUDE.md defines a format, follow it.

## Review

Check the draft yourself against the Constraints above and fix what falls short. Then ask for approval with a summary the user can decide from without opening the file:

```
## What you are approving
**For**: {who it is for and the problem, 1–2 lines}
**It will**: {the What, 3–7 lines}
**It will not**: {the What Not items most likely to surprise}
**Success means**: {the measurable criteria}

## Filled in by inference — say if any is wrong
1. {section}: {what was inferred}
```

If the user asks for revisions, continue the dialogue.
