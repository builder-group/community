---
description: Review staged changes, optionally fixing defects in a loop
argument-hint: '[--fix]'
disable-model-invocation: true
---

Review staged changes before committing. Include unstaged or untracked changes only when explicitly asked. If you made these changes in this session, run the review in a sub-agent with fresh context.

## Modes

- Without `--fix`, this is review-only: do not edit, stage, commit, switch branches, or run any git-mutating command.
- With `--fix`, fix the confirmed defects in the working tree without staging them, then review the staged changes together with your fixes again with a fresh sub-agent. Stop when a review finds no confirmed defects, or after three rounds, and report what was fixed and what is still open.

## Scope

- Inspect `git status --short --branch` and `git diff --staged`, and state the scope. If nothing is staged, say there is nothing in scope instead of reviewing unstaged changes.
- When asked to include the working tree, also inspect `git diff` and read relevant untracked files.

## Review

- Read the changed code and enough surrounding implementation, contracts, and applicable rules to assess behavior.
- Look for bugs, regressions, security risks, and material performance or compatibility problems. For public packages, consider exported types, entrypoints, and documented behavior.
- Look for code that is harder to maintain than it needs to be: needless complexity, duplication, or ignoring an existing pattern or helper. Name the simpler alternative.
- Before reporting a defect, check it against the code and drop it if its triggering condition cannot occur.

## Report

- Lead with findings ordered by severity: file and line, the concrete triggering condition and consequence, and the smallest practical fix. Explain remaining uncertainty instead of presenting speculation as a defect.
- Report rule conflicts and maintainability issues separately from defects.
- Report verification performed, gaps, and assumptions. Say when there are no actionable findings.
- Suggest a concise commit message for the reviewed changes, even when findings remain.
- Keep it concise and focused on risks over praise.
