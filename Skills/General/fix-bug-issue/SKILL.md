---
name: fix-bug-issue
description: 'Fix a bug from its bug report or issue link (GitHub, Jira, Linear or any tracker): find the root cause, fix it on a new branch per affected repo without committing, add a regression test, then explain the fix for a newcomer. Use when the user says "fix this <issue link>", "fix this bug" or asks to fix, resolve or work on a bug, defect or broken behavior, in any project. Not for feature requests or refactors.'
---

# Fix Bug Issue

Fix the bug from the link without introducing new bugs. Leave the changes uncommitted and explain them for a newcomer.

## 1. Understand the bug
- Read the bug report with `gh issue view <link> --comments`. If the link isn't GitHub, fetch it with the available tools.
- Read the project's own guidance before anything else: `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md` and the README. They may name base branches, branch naming, test commands or which repo owns what.
- Work out which repos or parts (e.g. app, backend, frontend, shared library) are affected. Fix only what the bug needs.
- Reproduce the bug or trace it to its root cause before changing anything. Fix the cause, not the symptom.
- Use the `systematic-debugging` skill to find the root cause before proposing any fix.

## 2. Base branch and branch name
Before changing anything, look for existing work on the issue: `git worktree list` and `git branch -a --list "*<issue>*"`. If a branch or worktree for it exists, continue there, or ask the user if it isn't clearly the same work.

Otherwise the issue gets its own new branch in each affected repo, in the current checkout: check `git status` first (if there are uncommitted changes that don't belong to this issue, stop and ask), then `git fetch` and `git switch -c <branch> origin/<base>`. Use a separate worktree only when the user asks for one, or for parallel work (`delegate-issues`).

This step decides what that branch is based on and what it's called.
- Find the base branch for each repo, in this order:
  1. What the user said in this conversation.
  2. The project's guidance files (step 1).
  3. The branch the repo's recent PRs target: `gh pr list --state merged --limit 10 --json baseRefName`.
  4. The repo's default branch: `gh repo view --json defaultBranchRef` or `git symbolic-ref refs/remotes/origin/HEAD`.

  If these disagree, or several long-lived branches look plausible (e.g. `develop` and `develop-2.x`), ask the user instead of guessing.
- Name the branch as the `commit-pr-standards` skill says.

## 3. Fix
- Read the surrounding code first and fit the fix into it, following the project's existing style and patterns.
- Readable, clean code matters as much as a working fix: the next person must understand it quickly, and clear code hides fewer bugs. Prefer clear names, simple logic and small functions over clever code.
- Make simple improvements to the code you touch when they help: clear names, small functions, no duplication, no dead code. Keep them small and local, and don't refactor unrelated code.
- If several repos or parts are affected (e.g. a backend and its client), keep the contract between them (API, schema, shared types) consistent.

## 4. Don't create new bugs
- Find the other callers and usages of anything you change, and check them.
- Check edge cases: null/empty values, errors, old data, backward compatibility.
- Add or update a test that fails without the fix and passes with it. If the project has no tests for this area, say so.
- Run the project's tests, lint and build. Report failures honestly, and never hide a failing check.
- Review your own `git diff` before reporting, and remove anything that doesn't belong.

## 5. Do NOT commit
- Leave all changes uncommitted (working tree only) until the user says so.
- Don't stage, commit, push or open a PR unless asked.

## 6. Explain (for someone new to the project)
Finish with a short explanation in plain language:
- **The problem:** what was wrong and where it showed up for the user.
- **Root cause:** why it happened, and which parts of the project are involved (explain unfamiliar terms briefly).
- **What I changed:** file by file, and why.
- **Extra improvements:** any cleanup beyond the fix, and why.
- **How I checked it:** tests and manual checks, and what I couldn't verify.
- **Branches:** each repo's branch name, base branch and folder (the checkout, or the worktree path if there is one), noting that nothing is committed.
