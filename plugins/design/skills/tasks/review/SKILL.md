---
name: review
description: Use when reviewing a requirements page or a design, such as a brief or a page under designs/, alone or in a pull request, or reviewing one again after its fixes.
metadata:
  covers-moments: [review]
  loads-on: {run: gh pr diff 12}
  not-on: {run: gh pr view 12}
---

# Review requirements or a design

1. **Run the client's built-in review first**, on the pages under review, unless you are inside it or the caller says it has already run. Where the project selects `dev`, run it as `dev:review`'s "Run the native reviewer" says. Where there is none, or it can't read the pages, check them for errors and contradictions yourself and say so. The steps below add only what that review doesn't look for.
2. **Read what the page must answer to**: its requirements, the accepted designs and user decisions it touches, and the conventions of every plugin the project selects, each `design-checklist` included.
3. **Imagine an agent builds the page exactly as written**, and look for each of these. On a requirements page, look only for the wrong problem, a hidden decision, an empty test and a broken rule.
   - **The wrong problem.** The evidence doesn't show it, or meeting every goal would leave it unsolved.
   - **The wrong plan.** It misses a requirement or builds more than they ask. Or something the project already has, a library or a simpler approach would do, and the page never considered it or rejects it for a reason that doesn't hold.
   - **A hidden decision.** The page makes or leaves open a choice the user would want to make, and doesn't say so. In a full design, the detail contradicts the high-level design or holds a decision that belongs there.
   - **A missed failure.** Take the plan, its rollout and its rollback one step at a time: the step fails, stops halfway, runs twice, or runs beside another. The page doesn't say what happens, and someone would lose data, money, access or time.
   - **A guess.** Two agents could build it in different ways, and the difference would matter.
   - **An empty test.** A "done when" line would pass with its goal unmet. In a design, a "done when" line has no test, or its test would pass with the plan built wrong.
   - **A broken rule** of a convention from step 2. Name it.
4. **Drop** a finding about a detail the build can settle, and one against a choice the user made or accepted, unless you have evidence they didn't have. Report a wrong problem in requirements they accepted as a question for them, unless they have answered it.
5. **Report** each finding with its place, what would go wrong once built or which rule it breaks, and the smallest fix that keeps the page within `design:approach`'s length. Where the project selects `dev`, rate it and end as `dev:review` says, by the harm of building the page as written. Change nothing on the page, its status included: its writer fixes it, as step 6 of [design:write](../write/SKILL.md) says.

## Check

Check that the built-in review ran, or the report says why not; that each kind of problem step 3 lists for the page was looked for; that each finding says what would go wrong once built or names the rule it breaks; and that none reopens a choice the user made, other than as step 4 says.
