---
name: draft-pr
description: Commit the current work, push it and open a DRAFT pull request so the changes can be seen on GitHub while the work is still in progress - without linking the PR to its issue in a way that moves the issue out of "In progress" on the project board. Use when the user wants to see unfinished work on GitHub, share a work-in-progress diff, "open a draft PR", "push what I have so far", "WIP PR", or invokes /draft-pr. For finished work that is ready for review use commit-push-pr instead.
---

# Draft PR (work in progress)

Get unfinished work onto GitHub as a draft PR, so the user can read the diff there. The work is not done, so this skill is deliberately lighter than `commit-push-pr`: it does not require a green build, complete tests or a full description. It follows the `commit-pr-standards` skill for everything else (branch names, commit messages, safe pushing, base branch), so read it and the repo's own guidance files first.

Invoking this skill is the user's go-ahead to commit and push this work.

## Keep the issue "In progress"

Project boards usually move an issue to "In review" (or similar) when a PR is **linked** to it. GitHub links a PR to an issue when the PR description contains a closing keyword (`Fixes`, `Closes`, `Resolves` and their variants) followed by the issue, or when someone adds the issue under the PR's "Development" section. A draft is not ready for review, so it must not trigger that:

- In the PR description and in the commit messages, reference the issue with **`Refs #123`** (or `Refs owner/repo#123` for an issue in another repo), never a closing keyword. `Refs` still shows the PR in the issue's timeline, so it can be found from the issue, but does not link it.
- Don't add the issue under the PR's "Development" section, and don't add the PR to a project or change any project field.
- If a commit already on the branch says `Fixes`, leave it; just make sure the PR description doesn't.

When the work is finished, `commit-push-pr` changes the description to `Fixes`, which links the issue and lets the board move it.

## 1. Check the work
- `git status` and `git diff`: remove what should never be pushed, such as secrets (`.env`, credentials, local settings), large generated files and stray files. Unfinished code, TODOs and failing tests are fine here; that is the point of a draft.
- If a build or tests were already run in this session, note the result for the description. Don't block on a red build; say so in the description instead.

## 2. Branch
- Confirm you're on the issue's own branch: `git branch --show-current` (and `git worktree list` if worktrees are in use). If the work is on the base branch or on another issue's branch, stop and tell the user: it belongs on a new branch for the issue.
- If the branch name doesn't meet the standards (e.g. an auto-generated `claude/...` name), rename it before the first push: check the new name is free (`git ls-remote --heads origin <new>`), then `git branch -m <new>`.

## 3. Commit
- `git add <paths>` for the files that belong.
- A Conventional Commits message, with `Refs` for the issue. Write it to a temp file and run `git commit -F <file>`. Never skip hooks; if one fails, fix the cause or tell the user.
- If there is nothing new to commit but the branch has unpushed commits, go straight to pushing.

## 4. Push
- `git push -u origin <branch>`. If it's rejected, follow the standards ("Push"); never force-push.

## 5. Open the draft PR
- `gh pr view`: if the branch already has a PR, the push already updated it. Don't open another, and don't change it back to a draft or rewrite its description. Report its URL.
- Otherwise find the base branch as the standards say (`gh pr list --state merged --limit 10 --json baseRefName`).
- Write the description to a temp file and run `gh pr create --draft --base <base> --title "<title>" --body-file <file>`. The title follows Conventional Commits, like a normal PR. Use this description (or the repo's PR template, if it has one, with the same `Refs` rule):

```markdown
> 🚧 Work in progress, not ready for review.

## Summary
What this is heading toward (1-2 sentences).

## Related issue
Refs #123

## Done so far
- ...

## Still to do
- ...

## Build and tests
Not run yet / passing / failing: <what fails>
```

  End it with any attribution line the session asks for.

## 6. Report
Tell the user the branch, the commit hash(es) and the draft PR's URL. Say that the issue was referenced with `Refs`, so it stays "In progress", and that `commit-push-pr` will switch it to `Fixes` and mark the PR ready when the work is done.
