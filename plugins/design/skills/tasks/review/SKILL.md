---
name: review
description: Use when reviewing a requirements page or a design, such as a brief or a page under designs/, alone or in a pull request, and when fixing what a design review found and reviewing it again.
---

# Review requirements or a design

1. **Run the client's built-in review first**, on the pages under review, unless the caller says it has already run. Where the project selects `dev`, run it as `dev:review`'s "Run the native reviewer" says. The steps below add only what that review doesn't look for.
2. **Read what the page must answer to**: its requirements, the accepted designs and user decisions it touches, and the conventions of every plugin the project selects, each `design-checklist` included.
3. **Imagine an agent builds the page exactly as written**, and look for:
   - **The wrong problem.** The evidence doesn't show it, or meeting every goal would leave it unsolved.
   - **The wrong plan.** It misses a requirement or builds more than they ask. Or something the project already has, a library or a simpler approach would do, and the page never considered it or rejects it for a reason that doesn't hold.
   - **A hidden decision.** The page makes or leaves open a choice the user would want to make, and doesn't say so. In a full design, the detail contradicts the high-level design or holds a decision that belongs there.
   - **A missed failure.** Take the worked example, or a brief's approach, one step at a time: the step fails, stops halfway, runs twice, or runs beside another. The page doesn't say what happens, and someone would lose data, money, access or time.
   - **A guess.** Two agents could build it in different ways, and the difference would matter.
   - **An empty test.** A "done when" line has no test, or its test would pass with the plan built wrong.
   - **A broken rule** of a convention from step 2. Name it.
4. **Drop** a finding against a choice the user made or accepted, unless you have evidence they didn't have, and one about a detail the build can settle.
5. **Report** each finding with its place, what would go wrong once built, and the smallest fix, one that keeps the page within `design:approach`'s length. Where the project selects `dev`, rate it and end as `dev:review` says, by the harm of building the page as written. Leave the page's status alone.

## Acting on the findings

Fix them on the page, within `dev:review`'s round limit where the project selects `dev`. Give a brief one pass, and a second only if its approach changed. Review a full design on the most capable lane the project allows, and review what changed again.

## Check

Check that the built-in review ran, that each kind of problem in step 3 was looked for, that each finding says what would go wrong once built, and that none reopens a choice the user made without new evidence.
