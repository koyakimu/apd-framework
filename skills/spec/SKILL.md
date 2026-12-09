---
name: spec
description: >
  Generates or updates Spec documents from the Design document.
  Supports three modes: full (initial generation), add (new feature
  spec), and bugfix (edit an existing spec in place). Use before
  writing code when the user asks to implement a new feature or
  change user-visible behavior and no Spec covers it yet, even if
  the user did not ask for a spec; if APD is not initialized, propose
  initializing it (apd:init) first (for small changes in such repos, apd:plan is
  enough). Also use when the user asks to generate specs, add a
  feature spec, fix a bug spec, or run /apd:spec ("Spec を生成",
  "仕様書を作成", "機能追加の Spec", "バグ修正").
argument-hint: "[full|add|bugfix] [issue#?]"
---

# APD Spec — Generate and update specifications

The AI drafts the Spec; the human decides from a one-screen approval summary and does not need to open the Spec files.

## Always

- Do not write code until the Spec is approved
- Once approval is given (e.g. "go ahead and implement this"), enter Build right away following the `apd:go` procedure. Do not ask the user to type a command. Output a condition for `/goal` only when the user wants a long unattended run
- Every decision in `decisions.md` needs the user's choice before Build. Take it from the conversation and write it into the file yourself
- Do not put anything listed in the Design's What Not into the Spec
- Edit existing Specs directly and bump `version`. Do not pile up diffs in separate files
- Converse and write documents in the user's language; keep the templates' section names, IDs and frontmatter keys as they are (APD's Language rule)

## Preparation

Read: `docs/apd/design.md`, existing `docs/apd/spec-*.md` and `docs/apd/decisions.md` (if any), and the target issue in the project's tracker (if any, e.g. `gh issue view {number}`).

## Mode selection

Determine the mode from the user's instruction or the trigger type:

- **full** — initial full Spec generation
- **add** — feature-addition Spec (new spec file)
- **bugfix** — fix to an existing Spec (in-place edit)

If unclear, ask the user.

---

## Mode: full (initial full Spec generation)

### Scoping

Review every feature listed in the **What** section of the Design document, and decide **the scope of this cycle** in dialogue with the user:

1. List all features and propose classifying them as **in scope this time** and **out of scope (implemented in a later cycle)**
2. Ask for the user's decision and finalize the scope
3. **Record out-of-scope features in the backlog**. If the project has an issue tracker (the one CLAUDE.md or the user names; otherwise GitHub issues when `origin` is on GitHub and `gh` is installed), file them there with the `apd:scope-out` label (e.g. `gh issue create`). Otherwise, append them to `docs/apd/todo.md`
4. Generate Specs only for the features in the finalized scope

### Generation rules

1. Create a Spec for each in-scope feature (one file per feature)
2. Each Spec follows `${CLAUDE_PLUGIN_ROOT}/templates/spec.md` and includes:
   - `spec_id`: context abbreviation + sequence number (e.g. AUTH-001)
   - `issue_ref`: related issue number or ID in the project's tracker (if any)
   - `version: 1`
   - User story (who, what, why)
   - Acceptance criteria (Given/When/Then format)
   - UI description or mock instructions (where applicable)
   - Context boundary definition (inputs / outputs / dependencies)
   - **Test strategy** (AC Coverage table)
   - **Deliverable preview description** (for Specs that change a screen or the flow between screens; otherwise optional). What to make and where to put it: [previews.md](previews.md)
   - **Non-functional requirements**: write measurable ones as ACs (AC-NFR-xxx) in Given/When/Then format. For those that cannot be written in measurable form (security, etc.), state the delegate (/security-review, etc.) in the "Delegated non-functional requirements" section
3. If data flow between contexts is complex, summarize it in `docs/apd/cross-context-scenarios.md` (use a name distinct from `spec-*.md`)
4. Append any points that required a decision to `docs/apd/decisions.md`

### Output

1. **Spec files** — `docs/apd/spec-{slug}.md`. `{slug}` is the issue number if there is one, otherwise a short slug
2. **Approval summary** (see below)
3. **Appended decisions** — `docs/apd/decisions.md` (if any decisions arose)

---

## Mode: add (feature-addition Spec)

### Addition rules

1. Check consistency with existing Specs and report any contradictions
2. Create the new feature as a **new Spec file** (`docs/apd/spec-{slug}.md`)
3. If existing Specs are affected, edit those existing Specs directly and bump `version`
4. If cross-context data flow is affected, edit `cross-context-scenarios.md`

### Output

In addition to the full-mode output:

- Impact analysis on existing Specs
- List of existing Specs that need editing

---

## Mode: bugfix (fix to an existing Spec)

### Triage

First determine the cause:

- **Spec-caused** (missing or ambiguous specification) → edit the existing Spec
- **Build-caused** (implementation does not match the Spec) → report "This is Build-caused. I'll fix only the implementation without changing the Spec", and once the user agrees, start the fix right away following the `apd:go` procedure

### If Spec-caused

**Edit directly** the relevant `docs/apd/spec-{slug}.md`:

1. Fix the relevant AC, or add a new AC
2. Bump `version` in the frontmatter
3. Write the reason for the change in the git commit message
4. If a specification decision is needed, append it to `docs/apd/decisions.md`

---

## Technology selection (decisions.md)

In parallel with Spec generation, append the major technology choices to `docs/apd/decisions.md` and get the user's decision through the approval summary.

### Identifying technology choices that need a decision

For the following areas, list the items not already settled in CLAUDE.md:

- Programming language / runtime
- Framework / libraries
- Build tool / bundler
- Database / storage
- Infrastructure / deployment
- Other project-specific important technology choices

### Entry format

Append new decisions to `docs/apd/decisions.md` (newest on top):

```markdown
## D-{NNN}: {Decision title}
- **Date**: YYYY-MM-DD
- **Context**: {Why this decision is needed}
- **Options**:
  - A: {Option A (proposed by AI)}
  - B: {Option B (proposed by AI)}
- **AI Recommendation**: {Option the AI recommends}: {Summary of the reason}
- **Decision**: {What the user chose — written by the AI from the user's answer}
- **Reason**: {Why — the user's reason, or the accepted recommendation's}
- **Refs**: {Related spec / issue}
```

The canonical format is `${CLAUDE_PLUGIN_ROOT}/templates/decision.md`.

### Getting the user's decision

Present the decisions inside the approval summary (below), each with its options and your recommendation. Do not ask the user to edit `decisions.md`: take their answer from the conversation ("go with the recommendations", "B for the database") and write the Decision and Reason into the file yourself. If the user gives no reason, record the reason as the one in your recommendation that they accepted.

### When already settled in CLAUDE.md

If CLAUDE.md explicitly specifies the tech stack, you may skip appending decisions. However, ask the user "Are there any other technology choices we should consider?"

---

## Common output: Approval summary

The user decides from this summary, not from the Spec files: assume they will not open the files. Keep it to what fits on one screen, in plain language, and put it in the conversation when you ask for approval.

```
## What you are approving
**You will be able to**: {3–7 lines: what changes for the user of the product, in their terms. No file names, no AC IDs}
**Not included**: {what this cycle leaves out, including anything the user might assume is in}
**How you will check it**: {the headings of "How to try it": what they will be asked to try after Build}

## Decisions needed from you
1. {decision}: A {…} / B {…} — recommended: {A, because …}
   {hard-to-undo ones first: data structures, external interfaces, anything that costs money}

## Filled in by inference — say if any is wrong
1. [{spec_id}] {what was inferred}

Specs: {paths}  Preview: {path, if one was made}
```

- Leave a section out when it is empty. If there is nothing to decide and nothing inferred, say so in one line
- When a Spec changes what a screen looks like or how screens connect, make a deliverable preview (a static HTML mock, or a Mermaid diagram for a flow) before asking for approval and link it here: a picture is read where a long Spec is not. For other Specs a preview stays optional

## Before presenting (your own check, not shown to the user)

Check these yourself and fix what fails. Raise an item with the user only when you cannot fix it, as a line under "Decisions needed from you":

- Every in-scope feature has a Spec with a user story, acceptance criteria, context boundary and test strategy (AC Coverage), and a UI description where it applies
- Nothing listed in the Design's What Not has slipped into a Spec
- Every decision that arose is in `decisions.md`

## Approval

Approval is the user's reply to the summary. Record their decisions in `decisions.md`, apply any corrections to the Specs, and show the summary again only for the parts that changed. Every decision needs the user's choice before Build starts; "go with the recommendations" is a choice.
