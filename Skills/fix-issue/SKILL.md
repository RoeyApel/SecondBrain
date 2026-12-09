---
name: fix-issue
description: Fix a GitHub issue given its link, on new branches, without committing. Use when the user says "fix this <issue link>" or asks to fix, resolve or work on an issue. Covers the app (base develop-2.6), the server and the front (base develop-v2).
---

# Fix Issue

Fix the issue from the link without introducing new bugs. Leave the changes uncommitted and explain them for a newcomer.

## 1. Understand the issue
- Read the issue with `gh issue view <link> --comments`. If the link isn't GitHub, fetch it with the available tools.
- Work out which part(s) are affected: **app**, **server**, **front**. Fix only what the issue needs.
- Reproduce the bug or trace it to its root cause before changing anything. Fix the cause, not the symptom.

## 2. Branches
- Run `git status` first. If the tree is dirty, stop and tell the user.
- Create a new branch for each affected repo from its base branch:
  - app: base `develop-2.6`
  - server and front: base `develop-v2`
- Name branches `fix/<issue-number>-<short-slug>`.
- Never work on or push to the base branches.

## 3. Fix
- Read the surrounding code first and fit the fix into it.
- Readable, clean code matters as much as a working fix: the next person must understand it quickly, and clear code hides fewer bugs. Prefer clear names, simple logic and small functions over clever code.
- Make simple improvements to the code you touch when they help: clear names, small functions, no duplication, no dead code. Keep them small and local, and don't refactor unrelated code.
- If server and front are both affected, keep the API contract between them consistent.

## 4. Don't create new bugs
- Find the other callers and usages of anything you change, and check them.
- Check edge cases: null/empty values, errors, old data, backward compatibility.
- Add or update a test that fails without the fix and passes with it. If the project has no tests for this area, say so.
- Run the project's tests, lint and build. Report failures honestly, and never hide a failing check.
- Review your own `git diff` before reporting, and remove anything that doesn't belong.

## 5. Do NOT commit
- Leave all changes uncommitted (working tree only) until the user says so.
- Don't stage, commit, push or open a PR unless asked.

## 6. Explain (for someone new to the app)
Finish with a short explanation in plain language:
- **The problem:** what was wrong and where it showed up for the user.
- **Root cause:** why it happened, and which parts of the app/server/front are involved (explain unfamiliar terms briefly).
- **What I changed:** file by file, and why.
- **Extra improvements:** any cleanup beyond the fix, and why.
- **How I checked it:** tests and manual checks, and what I couldn't verify.
- **Branches:** names and base branches, noting that nothing is committed.
