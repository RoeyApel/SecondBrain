---
name: working-with-worktrees
description: The rules for git worktrees in any repository - every issue is worked on in exactly one worktree with its own branch, existing work for the issue is looked for before starting, and changes are never made or committed in the main checkout or in another issue's worktree. Use before starting work on an issue, bug or feature (fixing, implementing, investigating with changes), before handing an issue to a subagent or another session, before committing, pushing or opening a PR, and whenever creating, choosing or moving between worktrees. Other skills that touch worktrees (fix-bug-issue, commit-push-pr, delegate-issues) defer to this one.
---

# Working With Worktrees

Every issue is worked on in its own git worktree, on its own branch. One issue, one worktree, one branch, so several issues in one repo can be worked on in parallel without touching each other.

## 1. Check before starting
Before changing anything for an issue, look for work that already exists for it:

```bash
git worktree list
git branch -a --list "*<issue>*"
```

Search by the issue number (e.g. `*364*`) and, when the branch might not carry the number, by a word from its title.

- **A worktree or branch for this issue exists:** continue there, or ask the user if it isn't clear that it's the same work. Don't start a second one.
- **Nothing exists:** create the issue's worktree (step 2).

## 2. Create the issue's worktree
- `git fetch` first, so the branch starts from the up-to-date `origin/<base>`.
- Create the worktree with a new branch for the issue: `git worktree add <path> -b <branch> origin/<base>`.
- Do every change for the issue inside that worktree.

The base branch and branch name come from the skill doing the work (e.g. `fix-bug-issue`, `commit-push-pr`).

## 3. Stay in the issue's worktree
- Never make or commit an issue's changes in the main checkout or in another issue's worktree.
- Never commit one issue's changes to another issue's branch, and never reuse an existing branch for a new issue.
- Follow-up work on the same issue (review fixes, extra commits) stays in that issue's worktree and branch, and goes to its existing PR.

## 4. Handing off an issue
When another session or a subagent will do the work:
- Give each issue to exactly one session or subagent. Never run two attempts at the same issue in parallel, and don't also work on it yourself.
- Tell it which worktree and branch to use, or to create them, so it never works in the main checkout.

## 5. Before committing, pushing or opening a PR
- Run every step from the issue's own worktree, on its own branch. Check with `git worktree list` and `git branch --show-current`.
- If the work isn't in the issue's worktree (e.g. it's in the main checkout or on another issue's branch), stop and tell the user. The fix is to create the issue's worktree (step 2) and move the changes there, not to commit them where they are.
