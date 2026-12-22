---
description: Review a change with a fresh agent
argument-hint: '[branch]'
disable-model-invocation: true
---

Start a review agent with fresh context on $ARGUMENTS against its base branch, or on the staged changes when no branch is given. Report its findings; any fixes are yours, followed by a review from a new agent.

The maintainer's sessions give it the review brief from their private workspace, `AGENTS/review.md` of the `hub` folder beside the main checkout (`../hub/AGENTS/review.md` from there). Without it, the agent reviews the change for bugs, regressions and needless complexity against the root [AGENTS.md](../../AGENTS.md) and [`.agents/rules/`](../rules/), and reports findings first with file, line and the smallest fix.
