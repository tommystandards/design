---
name: approach
description: Use when writing, reviewing or updating a design, checking its status, or building or finishing code that follows an accepted design.
metadata:
  covers-files: ["designs/**/*.md"]
  loads-on: {write: designs/export.md}
  not-on: {write: docs/export/README.md}
---

# Design approach

Owns what a design is and contains at each level, its status words, linking the accepted designs a change follows, changing it before it is built, the docs each step updates, and freezing it once built.

- A design is the plan of how a change will work, written before the build for the user to read and accept, and the template the build starts from. Tell it as a story, in the present tense, as the system will work once built, in plain words, short bullets and tables. Use a diagram or a code snippet wherever it tells a part better than words, and neither for its own sake.
- State only the current plan. A design holds no change log, no list of designs it departs from and no reversed or superseded marks.

### Contents

- Open a full design with its **high-level design**: how it works in a few lines, not its problem or goals; its main diagram, or why it has none; its key code, or why it has none; and one row for each decision that is B1 no, B3 yes or B5 yes in `design:levels`, changes what a user sees, costs money or reverses a principle or accepted decision. None of these sits only in the detail below, which agrees with the high-level design.
- The **key code** is what the agent building the change must get right, always shown as code in the project's own language: the file layout, with what each new or changed file owns, and the types, signatures, settings, commands or stored data the rest of the change depends on. Leave out code the build can settle by itself. A change to the key code that alters no row of the decisions table counts as a change to the detail.
- A full design covers each of these, with a reason of a few words beside each part, rule and decision, laid out as the project's documentation convention says:
  - **The boundary**: what is inside the change, what is outside it, and what it talks to.
  - **The plan**: the mechanism, with each rule and why it holds.
  - **The decisions**: each marked decided or undecided, with the options considered, the one chosen and why, and what was given up.
  - **What could go wrong**: each risk and what is done about it, covering load on consumers, alerting, unknown subscribers, readiness of what depends on it, re-runs and partial failure, and writes that destroy good data.
  - **The tests**: the acceptance cases, each something to observe, mapped to a "done when" line of the requirements.
  - **Running it**: prerequisites, the steps for each environment, their order and the rollback.
  - **The delivery**: the steps, and the pull requests only where `dev:pull-requests`' split test holds or the user splits it, each with its state, acceptance cases and what it needs, and each pull request its base branch.
  - **The checklist answers**, as below.
  - **The open questions**, each with someone who will answer it.
  - **The status**, and a closing line saying what was not verified and when the code was read. Review passes go in the pull request.
- Link the requirements, which alone state the why.
- Keep a full design to about ten pages, splitting a larger one into sub-designs. A brief is one page of about 80 lines: a table of facts, the main diagram or why it has none, the requirements, the approach, which opens with the key code or why it has none, a decisions table only for real choices, the tests and any risks, with a glossary or numbered sections only where it needs them. Neither length counts code blocks or the main diagram with its table and spec.
- Answer, in the design, the design checklist of every plugin the repository selects, such as `rust:design-checklist`. A brief answers the items the change touches, one line each, and says "unchanged" for the rest in one line. A full design answers every item or says why it doesn't apply. The key code answers each item it shows; fold the other answers in a `<details>` block.

### Status

- A design or requirements page is **Proposed** until the user accepts it, then **Accepted**, then **Built** once everything in it has shipped. Only the user's acceptance sets Accepted, as `design:levels` says.
- Outside the repository, use that place's words for these, and write Built on the page where it has none for it.

### Linking accepted designs

- Link, in every pull request, each design the change follows.

### Changing the plan

- When the approach changes before the design is built, including through review or a change that departs from it, rewrite the design so it states the current plan, before the code.
- A pull request that edits a design names each design file, each changed decision in plain words and, for a full design, whether its high-level design changed. Acceptance follows `design:levels`.

### Once built

- Each step updates the project's docs in the pull request that holds the step, in the present tense and written from the code as built: how it works, and how to run it and roll it back. Where a split lands pull requests in an integration branch, they may leave their docs to the cutover pull request.
- The pull request that brings the last of an Accepted page to the default branch marks it Built. Until that merge the page is still Accepted. Mark a page kept outside the repository once that pull request merges.
- Never edit a Built page, not even a dead link. It binds no change: a later one updates the code and the docs, and gets a page of its own where its level needs one, starting from the docs.
- When the user drops what is left of a page, cut the page to what shipped and mark it Built once they accept that. If none of it shipped, delete it and the links to it, except in Built pages, or retire it as its place outside the repository does.

```text
Brief: "Rust checklist: error-handling: a new SerializeError variant; the rest unchanged."
For a split change, step 2 of 3 merges: it updates docs/sessions/README.md; the design stays Accepted.
Step 3 merges: docs/sessions/README.md says how sessions work, and designs/sessions.md is marked Built.
A later bug fix changes the code, and that README where behaviour changes.
```

## Check

Check that a design covers what its level needs, has its main diagram and its key code or says why it has none, holds no diagram or code that tells nothing the words don't, states only the current plan with no change log or record of earlier approaches, links its requirements without repeating them and is Proposed, Accepted or Built; that a full design's high-level design holds every decision listed for it and the detail contradicts none of it; that a pull request editing a design says what changed as "Changing the plan" asks; that each pull request links the designs it follows and, unless it merges into an integration branch, updated the docs; that an integration branch's final pull request wrote what its steps left to it; that an approach change reached the design before the code; that the docs match the code as built; that each page whose last part shipped was marked Built; and that no change edited a Built page.
