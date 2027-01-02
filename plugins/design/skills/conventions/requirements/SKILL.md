---
name: requirements
description: "Use when writing or reviewing requirements, acceptance criteria or a vision page: the what and why of a change or product."
metadata:
  covers-files: ["designs/*.md", "designs/**/requirements.md", "VISION.md"]
  loads-on: {write: designs/export/requirements.md}
  not-on: {write: designs/export/design.md}
---

# Requirements

Owns the words "requirements" and "design", what a requirements page and a vision contain, and the lifecycle of each.

- Call the what and why **requirements** and the how **design** in every document, in place of "PRD", "spec", "proposal" or "RFC".
- A requirements page covers each of these, in plain words and short bullets:
  - **The main diagram** of what takes part and what moves between them, as its users see it, or why it has none. A brief has one for both halves.
  - **The problem**, with evidence: what breaks today, an incident or a measurement.
  - **Who it's for**: the users, readers or consumers affected.
  - **Goals**, as outcomes someone can observe.
  - **Non-goals**: what a reader might expect that is out.
  - **Constraints**, such as working on Windows or offline.
  - **Done when**: acceptance checks a person can observe, from which the design's tests come.
  - **Blast radius and proposed level**, naming what the change will build, its size and the factors in `design:levels`.
  - **Links**: the work item, the vision lines it serves, any document it answers, and incidents.
  - **Open questions**, each with someone who will answer it.
- Keep requirements to the what, with a code block of what its users will meet, such as the command, its output or a setting, where that tells it better than words. Modules, types, libraries and files its users don't meet belong to the design, unless a constraint forces one, such as "must stay Python until the cutover".
- Fit a full level's requirements on two pages, counted as `design:approach` counts a design. A brief's are the first half of its page, a few bullets under each part.
- Requirements are accepted as `design:levels` says, and take the status words of `design:approach` and its rules for a page once built or dropped.

### The vision

- Keep a product's standing what and why in its vision, the one living requirements document, `VISION.md` at the repository root. It holds what the product is, who it's for, its principles, non-goals and who owns what, each standing decision with a dated source, and open questions with owners. How the product is built and the status of work live elsewhere.
- Change the vision only by its owner's dated decision. It has no design status.

```text
Problem: reports can only be read in the tool, so analysts retype them into spreadsheets.
Goals: an analyst opens a report in their own tools without retyping it, one at a time, in bulk or saved nightly.
Non-goals: importing edited reports back.
Done when: `mytool export report-1` writes a file that opens in a spreadsheet with every column intact, `--all` writes one for each report, and a nightly export appears in the chosen folder.
Level: brief (exports one report, exports them all and saves exports nightly; large, the file format is open; reverts cleanly, B1).
Design, not requirements: "Add a csv crate and an Exporter trait".
```

## Check

Check that a requirements page covers each part and names no module, type, library or file except as a constraint or something its users meet, and that the vision is the root `VISION.md`, dates each standing decision and holds no design status or build plan.
