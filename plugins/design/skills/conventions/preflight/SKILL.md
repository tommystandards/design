---
name: preflight
description: Use when starting, resuming, building, delegating or handing off any change, to state its design level before the first edit and follow the accepted designs it builds.
metadata:
  covers-moments: [plan]
  covers-commands: ["tj lane", "tj handoff", "tj fork"]
  loads-on: {write: src/export.rs}
  not-on: {run: cargo test}
---

# Preflight

Owns the line that states a change's level before its first edit, and following the accepted designs it builds.

- Before the first edit of any change, read the accepted designs, not yet built, that decide any of it, and check each part they decide against the change's requirements and every decision the user made since accepting it: a part these contradict is a departure, researched as new work.
- Then judge the level of the rest, departures included, as [design:levels](../levels/SKILL.md) says, none when nothing is left and the change departs from none of them, and state it in one line, naming each behaviour or part it will build, its size, its deciding factors, any floor and those designs, and, for large work at none, who or what settled its choices.
- Before building a behaviour or part the line doesn't name, including one a review asks for, judge the level again, counting everything already built that those designs don't decide, and state a new line.
- Build to them. Where you can't build to one, stop and change it as [design:approach](../approach/SKILL.md) says before departing from it. Give their paths or links, and the user's decisions since, to anyone you delegate or hand the build to.
- At none, start without asking.

```text
"Level none: corrects a README typo; small, reverts cleanly."
"Level brief: queues edits, retries uploads and resumes sessions after a lost connection; large, and where the queue lives is open."
```

## Check

Check that one line stated the level, naming what the change will build, its size, its factors, any floor and the accepted designs that decide any of it, before the first edit, that the latest line names every behaviour and part the change built, that each part they decide was first checked against the requirements and the user's later decisions, that the change built to those designs or changed them first, and that each delegation or handoff of the build gave their paths or links and those decisions.
