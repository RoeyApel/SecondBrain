---
name: commit-push-pr
description: Commit the current work, push the branch and open a pull request, in any repository, following the commit-pr-standards skill. Use when the user asks to commit, push, open/create a PR, "ship this" or "send it for review". Only commits or pushes when the user asked for it.
---

# Commit, Push and Open a PR

Do the work: commit, push, open the PR. What counts as right (message format, branch names, PR description, checklist) is in the `commit-pr-standards` skill. Read it, and the repo's own guidance files it names, before step 1.

Only do the steps the user asked for: "commit" means commit only; "push" means commit and push; "open a PR" means all of it. If the skill is invoked by name (e.g. `/commit-push-pr`) with no other instruction, do all three.

## 1. Check the work
- `git status`, `git diff` and `git diff --staged`: remove anything that doesn't belong.
- Run the project's build, lint and tests when possible.
- If something fails the standards ("Before committing"), fix it or tell the user before going on.

## 2. Branch
- Confirm you're on the issue's own branch (in its worktree, if it has one): `git branch --show-current` and `git worktree list`. If the work is on the base branch or on another issue's branch, stop and tell the user: it belongs on a new branch for the issue, not committed where it is.
- If the branch name doesn't meet the standards (e.g. an auto-generated `claude/...` name), rename it before the first push: check the new name is free (`git ls-remote --heads origin <new>`), then `git branch -m <new>`.

## 3. Commit
- `git add <paths>` for the files that belong.
- Write the message to a temp file and run `git commit -F <file>`.

## 4. Push
- `git push -u origin <branch>`. If it's rejected, follow the standards ("Push").

## 5. Open the PR
- Find the linked issue and the base branch as the standards say (`gh pr list --state merged --limit 10 --json baseRefName` shows where recent PRs went).
- `gh pr view`: if the branch already has a PR, the push already updated it; don't open another. If it is a work-in-progress draft (e.g. opened by `draft-pr`, with `Refs #123`), rewrite its description to the standards' template with `Fixes #123` (`gh pr edit --body-file <file>`), and once CI is green mark it ready with `gh pr ready`.
- Write the description to a temp file, then `gh pr create --base <base> --title "<title>" --body-file <file>`, adding `--draft` when the standards call for it.

## 6. Finish
- Go through the standards' PR checklist and fix or report what's missing. Check CI with `gh pr checks`.
- Report to the user: branch name, commit hash(es) and the PR URL.
