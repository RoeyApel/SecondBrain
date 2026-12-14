---
name: working-with-worktrees
description: The rules for branches and git worktrees when working on issues, in any repository - every issue gets exactly one branch of its own, existing work for the issue is looked for before starting, and a separate worktree is used only when the user asks for parallel work or explicitly asks for a worktree. Use before starting work on an issue, bug or feature (fixing, implementing, investigating with changes), before handing an issue to a subagent or another session, before committing, pushing or opening a PR, and whenever creating, choosing or moving between branches or worktrees. Other skills that touch branches or worktrees (fix-bug-issue, commit-push-pr, delegate-issues) defer to this one.
---

# Working With Worktrees

Every issue gets exactly one branch of its own. By default that branch lives in the current checkout. A separate git worktree is used only when the user asks for it (step 3).

## 1. Check before starting
Before changing anything for an issue, look for work that already exists for it:

```bash
git worktree list
git branch -a --list "*<issue>*"
```

Search by the issue number (e.g. `*364*`) and, when the branch might not carry the number, by a word from its title.

- **A branch or worktree for this issue exists:** continue there, or ask the user if it isn't clear that it's the same work. Don't start a second one.
- **Nothing exists:** create the issue's branch (step 2, or step 3 when a worktree is called for).

## 2. Default: a new branch in the current checkout
- Check `git status` first. If there are uncommitted changes that don't belong to this issue, stop and ask the user; don't carry them onto the new branch and don't discard them.
- `git fetch`, then create the issue's branch from the up-to-date base: `git switch -c <branch> origin/<base>`.
- Never work directly on the base or default branch.

## 3. When to use a worktree
Only in these cases:
- **The user asks for parallel work:** several issues at the same time, or work handed to sessions or subagents that run at the same time (e.g. `delegate-issues`). Each issue then gets its own worktree, since parallel work can't share one checkout.
- **The user explicitly asks for a worktree** for the issue.

Otherwise don't create one. To create it: `git fetch`, then `git worktree add <path> -b <branch> origin/<base>`, and do every change for the issue inside that worktree.

The base branch comes from the skill doing the work (e.g. `fix-bug-issue`); the branch name follows `commit-pr-standards`.

## 4. Stay on the issue's branch
- Never commit one issue's changes to another issue's branch, and never reuse an existing branch for a new issue.
- If the issue has a worktree, make every change there, never in the main checkout or in another issue's worktree.
- Follow-up work on the same issue (review fixes, extra commits) stays on that issue's branch (and in its worktree, if it has one), and goes to its existing PR.

## 5. Handing off an issue
When another session or a subagent will do the work:
- Give each issue to exactly one session or subagent. Never run two attempts at the same issue in parallel, and don't also work on it yourself.
- Tell it which branch to use. If it runs in parallel with other work, give it its own worktree (step 3) so it never works in the main checkout.

## 6. Before committing, pushing or opening a PR
- Run every step on the issue's own branch, in its worktree if it has one. Check with `git branch --show-current` (and `git worktree list`).
- If the work is on the base branch or on another issue's branch, stop and tell the user. The fix is to create the issue's branch (step 2) and move the changes there, not to commit them where they are.
