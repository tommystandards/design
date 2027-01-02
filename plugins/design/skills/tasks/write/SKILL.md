---
name: write
description: Use when starting or resuming any change, to take it from its level through requirements, design, review and acceptance, then build it in steps that document what shipped.
metadata:
  covers-new-files: ["designs/**/*.md"]
  loads-on: {create: designs/export.md}
  not-on: {write: designs/export.md}
---

# Write requirements and a design

Follow these steps for every change, before its first edit.

1. **Read the accepted designs** that decide any part of the change's approach, as `design:preflight` says, and link each.
2. **Judge the level** for the rest as `design:levels` says, and state it as `design:preflight` says. At level none, go to step 8; at brief or full, wait for the user's confirmation through the confirmation channel where there is one, as `design:levels` says.
3. **Research to the level**, starting from what the code does today. Treat an approach the user didn't decide, whether from a handoff or delegation message, a research note, a design that doesn't bind the change or your own first idea, as one candidate. For each part of the mechanism that neither the user nor an accepted design you still follow decides, list the candidates and compare them before choosing, including the parts nobody questioned.
   - **brief**: the area's code, docs, contributor instructions and existing designs; the candidate approaches compared; a survey of existing libraries when the change adds general-purpose code; the checklist items the change touches.
   - **full**: all of that, then trace today's behaviour end to end, compare the options with prior art, survey packages as each stack checklist asks, read the area's incidents and legacy code, and list every dependent: consumers, subscribers, alerting and the readiness of what depends on the change.

   End the research with the key code `design:approach` asks for, at a full level once the requirements are accepted, rather than leave it to the build. Prove in a spike each library call or command in it that the project doesn't use yet, and mark as not verified one whose effects would leave the scratch worktree.
4. **Write the requirements** as `design:requirements` says. At a full level, wait for the user to accept them before drafting the design.
5. **Write the design** as `design:approach` says, with status Proposed, answering the `design-checklist` convention of each selected plugin as the level asks. Take those conventions from a plugin or command the project provides where there is one, otherwise from the session's skill list.
6. **Have it reviewed independently**, as [design:review](../review/SKILL.md) says, by a reviewer that didn't write it, such as another agent session, and for a full design on the most capable lane the project allows. Fix what it finds, within `dev:review`'s round limit when the project selects `dev`, and put its questions to the user in step 7. A brief gets one pass, and a second only if the approach changed; what changed in a full design is reviewed again. When the project's pull-request review gate reviews the design's pull request as that skill says, and a full design on that lane, that review is this one, and no separate pass runs first. Otherwise run the passes first.
7. **Hand it to the user**: give the link and wait for their go, as `design:levels` says. Whenever you describe a design in a reply, before this step too, show its key code there rather than a prose account of it.
8. **Build in steps**, starting from the design's key code, that each leave the project building and passing, each with acceptance cases from the design's tests, or stated in the pull request where the designs it follows have none that fit. Each pull request links each design it follows and updates the docs as `design:approach` says. Steps are an order of work inside one pull request unless `dev:pull-requests`' split test holds, or without `dev` unless the user splits them. Where they are split, how the pull requests are split and based is the rule of `dev:pull-requests` when the project selects `dev`, and an integration branch is for when merging those pull requests into the default branch would ship a half-built replacement, or when the user reviews the work as a batch. Its cutover is the pull request that brings it to the default branch.
9. **Keep it true.** When review or the build changes the requirements, the approach or the key code, rewrite the page first so it states the current plan, and list the change in the pull request, a design's as `design:approach` says, for acceptance where `design:levels` needs it. When the work outgrows its level line or meets a higher level's row, stop and judge it again, as `design:levels` says.
10. **Mark it Built** with the pull request that brings the last of it to the default branch, and never edit it after, as `design:approach` says.

## Check

Check that the level was stated before the first edit; at brief or full, that the steps ran in order: research to the level, comparing candidates for each part of the mechanism that neither the user nor a followed design decides, full requirements accepted before the key code is settled and the design written, each library call or command in the key code that the project didn't use yet proved in a spike, or marked not verified where a spike would have effects outside its worktree, an independent review before the hand-over, and the user's confirmation of the level and acceptance before code beyond a spike; and at every level, that the steps went into one pull request unless `dev:pull-requests`' split test held or the user split them, that each build step had its acceptance cases and docs (a step merging into an integration branch may leave its docs to the cutover), and a page it finished was marked Built as `design:approach` says.
