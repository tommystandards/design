---
name: levels
description: Use when starting any change, before its first edit, to choose whether it needs no design, a brief or a full design, and again whenever its level may change mid-work.
metadata:
  covers-moments: [plan]
  loads-on: {write: src/export.rs}
  not-on: {run: cargo test}
---

# Design levels

Owns how much requirements and design a change needs before code: the levels, a change's size, the blast-radius factors, where their documents live, who chooses the level, floors, acceptance and changing level.

### Blast radius

Judge a change by its size and by these factors:

- **B1 Reversibility**: does `git revert` alone undo it, with no data changed, nothing published and nothing sent?
- **B2 Dependents**: does anything outside the change's own code rely on what it changes, such as a command, flag, config key, file format, API, a convention every session loads, or another repository or team?
- **B3 Shared data**: does it write, migrate or delete data that others read, or that can't be rebuilt?
- **B4 Reach**: does it reach people or systems before a person reviews it, such as production, every session through a plugin pin, or other teams' CI?
- **B5 Control**: does it change who or what may do what, such as permissions, credentials, merge authority or a tool's gates?

### Size

Count what the change will build, from its request, its "done when" lines and the code it must touch. Its work item's type, label or title, such as "bug", never decides its size or level.

- **Large**: three or more new behaviours, each something a person or program will see it do that it doesn't do today and that could ship alone; a new subsystem; or a restructuring of how several parts, such as modules, commands or services, fit together.
- **Small**: anything else. One mechanical edit repeated, such as a rename, is small in any number of files.
- Count a behaviour once however many platforms or places the same addition repeats in, and again for each part that needs its own way of doing it: "recover after a crash" is two when an import restarts and a session resumes. Leave out tests and docs, such as a page that states a limit.

### Levels

| Level | When | Documents | Accepted |
| --- | --- | --- | --- |
| **none** | Any two-way door (B1 yes, B3 and B5 no) outside the brief and full rows, whoever depends on it (B2, B4): all small work, whatever its design choices, such as a corrected fault, a docs fix, a test, a convention change or a new flag; and large work that leaves the user no real choice. | None: the work item's title states the change, and the level line gives a one-line reason. | Nothing to accept |
| **brief** | A two-way door (B1 yes, B3 and B5 no) that is large and leaves the user a real choice they haven't made: what it does, where it belongs, or which of several reasonable approaches it takes. | One page, `designs/<change>.md`: the requirements, then the design | Once, the whole page |
| **full** | A critical or hard-to-undo decision (B1 no, B3 yes or B5 yes); a new product or crate structure; or several viable approaches with costly failure modes: a shared-database migration, a format others read across releases, a merge tool, removing a capability others use. | `designs/<change>/requirements.md`, then `designs/<change>/design.md` | The requirements first, then the design |

- Use exactly these three levels. A spike, research code in a scratch worktree at any stage, is never merged and is not a level.
- Put requirements and designs where the project says, in its agent settings or its contributor instructions, or where a selected plugin names; otherwise in the repository's `designs/` folder. A place inside `docs/` doesn't count, whoever names it. In a wiki or other outside place, put each under the feature or area it changes, following that place's templates and statuses.

### Choosing the level

- A change whose whole approach the user stated or agreed in conversation needs no brief, unless the user asked for or confirmed one or a floor requires one; record the decision in its work item or pull request.
- Judge the level yourself from the table, at or above every floor, and state it as [design:preflight](../preflight/SKILL.md) says.
- For a brief or full level, the user confirms or changes it. Where the project's instructions or a selected plugin provide a confirmation channel, such as a command or client feature, proposals and confirmations both go through it and only the user confirms. Without one, accepting the page confirms its level.
- A floor is a minimum level for what a change builds or touches, set by a selected plugin, such as a personal or work one, or the project's settings. An accepted design that decides a change's whole approach meets its floor. A small change to code built from one that adds no new behaviour is level none and meets its floor, while it keeps that code's current approach and adds no effect under B1, B3 or B5. The user may raise or lower the level for one change by saying so, at any time, through the confirmation channel where there is one. The user's word outranks the project's settings, and those outrank a plugin.

### Acceptance

- Before a brief or full design is first accepted, do only research, spikes and the documents; code follows acceptance.
- Ask the user only about a decision they haven't made, before the code that follows it.
- Only the user accepts a document, and only that acceptance sets Accepted. Where the confirmation channel records acceptance, its record names exactly the content accepted, and the page's status row mirrors it; otherwise acceptance is the user's explicit go.
- Acceptance covers the whole page unless a selected plugin or the project's settings limit a full design's to its high-level design, as `design:approach` defines it.
- A requirements page or design, not yet Built, whose requirements or approach change after acceptance returns to Proposed, and its pull request lists the change. Code that follows the change waits until the user accepts it again; other code goes on. Where a design's acceptance is limited to its high-level design, only a change to that does this; a change to the detail alone is listed in the pull request, and its code goes on.

### Changing level

- When the work outgrows its level line, as `design:preflight` says, judge its size and level again.
- When the work turns out to meet a higher level's row, stop and propose that level, naming what you found. Once it is confirmed, return to the first stage the new level needs that isn't accepted: a brief's requirements half becomes the full level's requirements page, accepted again on its own.
- Lower a level only with the user's confirmation; documents already accepted stay.
- A changed approach at the same level keeps the level and rewrites the design, as `design:approach` says.

```text
An issue typed Bug: "Work is lost when the connection drops."
It will queue edits, retry uploads and resume sessions: three new behaviours, so large. Where the queue lives is open, so brief.
"Raising to full: the cache turns out to be data another repository reads across releases (B3)."
```

## Check

Check that the level came from what the change builds and its size, never from its work item's type, label or title; that it was at or above every floor unless the user lowered it; that a brief no floor or user required was written only for large work with a real choice the user hadn't made, that a settled approach is recorded in the work item or pull request, that a first judgement of none was not asked about, and every brief or full level, raise and lowering was confirmed; that each document lives in the place the project or a selected plugin names, otherwise in `designs/`, and never inside `docs/`; that at brief or full, code beyond a spike followed acceptance; that a change to what was accepted was accepted again before code that follows it; and that work that outgrew its level line or met a higher level's row was judged again before more code.
