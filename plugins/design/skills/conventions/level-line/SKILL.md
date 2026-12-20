---
name: level-line
description: Use when starting or resuming any change, before its first edit, to state its design level in one line and read the accepted designs it follows, when building to them, or when delegating or handing off the build.
metadata:
  always-on: true
---

# Level line

Owns the line that states a change's level before its first edit, and following the accepted designs it builds.

- Before the first edit of any change, read each accepted design that decides part of it. Judge the level of what they leave undecided as [design:levels](../levels/SKILL.md) says, none when they decide all of it and the change departs from none of it, and state it in one line, naming what the change is, its deciding factors, any floor and those designs.
- Build to those designs. Where you can't, stop, say so, and change the design as [design:approach](../approach/SKILL.md) says before any code that departs from it.
- Put each such design's path or link in the instructions of any delegation or handoff of the build.
- At none, start without asking.

```text
"Level none: a README typo; reverts cleanly."
"Level none: step 2 of designs/sessions.md, which decides all of it; reverts cleanly."
```

## Check

Check that one line stated the level, naming what the change is, its factors, any floor and the accepted designs it follows, before the first edit; that the change builds to those designs or changed them first; and that each delegation or handoff of the build named them.
