---
name: preflight
description: Use when starting, resuming, building, delegating or handing off any change, to state its design level before the first edit and follow the accepted designs it builds.
metadata:
  always-on: true
---

# Preflight

Owns the line that states a change's level before its first edit, and following the accepted designs it builds.

- Before the first edit of any change, read the accepted designs, not yet built, that decide any of it, and check each part they decide against the change's requirements and every decision the user made since accepting it: a part these contradict is a departure, researched as new work.
- Then judge the level of the rest, departures included, as [design:levels](../levels/SKILL.md) says, none when nothing is left and the change departs from none of them, and state it in one line, naming what the change is, its deciding factors, any floor and those designs.
- Build to them. Where you can't build to one, stop and change it as [design:approach](../approach/SKILL.md) says before departing from it. Give their paths or links, and the user's decisions since, to anyone you delegate or hand the build to.
- At none, start without asking.

```text
"Level none: a README typo; reverts cleanly."
```

## Check

Check that one line stated the level, naming what the change is, its factors, any floor and the accepted designs that decide any of it, before the first edit, that each part they decide was first checked against the requirements and the user's later decisions, that the change built to those designs or changed them first, and that each delegation or handoff of the build gave their paths or links and those decisions.
