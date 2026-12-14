---
name: commit-push-pr
description: Commit the current work, push the branch and open a pull request, in any repository - Conventional Commits for commit messages and PR titles, one worktree and branch per issue, a properly named branch, a linked issue, tests and docs checked, and a complete PR description. Use when the user asks to commit, push, open/create a PR, "ship this", "send it for review", or to write a commit message or PR title/description. Only commits or pushes when the user asked for it.
---

# Commit, Push and Open a PR

Turn finished work into a reviewable PR: a clean branch, well-formed commits, and a description a reviewer can act on without asking questions.

## Precedence

1. The user's explicit instructions.
2. The repository's own `CONTRIBUTING.md`, PR template (`.github/pull_request_template.md` or similar), `CLAUDE.md` or `AGENTS.md`.
3. This skill.

Use this skill to fill the gaps, never to override the first two. Read those repo files before step 1.

Only do the steps the user asked for: "commit" means commit only; "push" means commit and push; "open a PR" means all of it. If the skill is invoked by name (e.g. `/commit-push-pr`) with no other instruction, do all three: commit, push and open the PR.

---

## 1. Check the work before committing

- `git status` and `git diff` (plus `git diff --staged`): review every change and remove anything that doesn't belong (debug output, stray files, unrelated edits). Never commit secrets (`.env`, credentials, local settings); warn the user if they ask to.
- Make sure the change includes tests, and that the README or docs are updated when behavior or an API changed.
- Run the project's build, lint and tests locally when possible. Report failures honestly; don't open a PR on a red build without telling the user.

## 2. Worktree and branch

Each issue has its own git worktree and its own branch, so several issues in one repo can be worked on in parallel.

- Run every step (commit, push, PR) from the issue's own worktree, on its own branch. Check with `git worktree list` and `git branch --show-current`.
- If the work isn't in a worktree yet (e.g. it's in the main checkout or on another issue's branch), stop and tell the user: the fix is to create a worktree with a new branch for this issue (`git worktree add <path> -b <branch> origin/<base>`) and move the changes there, not to commit them where they are.
- Never commit one issue's changes to another issue's branch, and never reuse an existing branch for a new issue. Follow-up work on the same issue (review fixes, extra commits) stays in that issue's worktree and branch, and goes to its existing PR.
- Never commit straight to the default branch (`main`/`master`/`develop`).
- Name the branch by the repo's convention (look at existing branches and the guidance files). Otherwise use `fix/<issue>-<slug>` for bugs and `feat/<issue>-<slug>` for features (`docs/`, `chore/`, `refactor/` likewise), dropping `<issue>-` when there is none.
- Before the first push, rename an auto-generated branch (e.g. `claude/<slug>-<random>`) to that convention with `git branch -m <new>`, without asking. Pick a name not already used locally or on `origin` (`git ls-remote --heads origin <new>`).

## 3. Commit (Conventional Commits)

Stage the files explicitly (`git add <paths>`, not `git add -A` blindly). Prefer one commit per logical step over one giant commit.

**Format:** `<type>(<scope>): <description>`

| Type       | Use for                                                      |
| ---------- | ------------------------------------------------------------ |
| `feat`     | A new feature                                                |
| `fix`      | A bug fix                                                    |
| `docs`     | Documentation only                                           |
| `style`    | Formatting, whitespace (no logic change)                     |
| `refactor` | Code change that neither fixes a bug nor adds a feature      |
| `test`     | Adding or updating tests                                     |
| `chore`    | Routine tasks, dependency bumps, tooling                     |
| `build`    | Build system or external dependencies                        |
| `ci`       | CI configuration and scripts                                 |
| `perf`     | Performance improvements                                     |
| `revert`   | Reverting a previous commit                                  |

**Rules**
- `scope` is optional: the module, feature or area touched (`auth`, `api`, `deps`).
- `description` is imperative, lowercase, no trailing period, and the whole first line stays under ~72 characters ("add login screen", not "Added login screen.").
- Use the body for the *why* when it isn't obvious from the title. Reference the issue in the body or footer (`Fixes #123`, `Refs PROJ-45`).
- **Breaking changes:** append `!` after the type/scope, or add a `BREAKING CHANGE:` footer saying what breaks and how to migrate.
- End the message with any attribution lines the session asks for.
- Never skip hooks (`--no-verify`) or signing. If a pre-commit hook fails, fix the cause and make a new commit; don't amend unless the user asks.

**Examples:** `feat(auth): add login screen` · `fix(api): return 404 when ride is missing` · `feat(api)!: email the customer when a product ships`

## 4. Push

- `git push -u origin <branch>`.
- Never force-push a shared branch. If the push is rejected, `git pull --rebase` and retry; stop and report on conflicts. Use `--force-with-lease` only on your own branch and only when the user agreed (e.g. after a rebase they asked for).

## 5. Open the PR

- **Issue first:** check for a related issue and link it. If there is none (other than a critical hotfix), tell the user and offer to draft one; don't open issues unasked.
- **Base branch:** what the user said, then the guidance files, then the branch recent PRs target (`gh pr list --state merged --limit 10 --json baseRefName`), then the default branch. Ask if they disagree.
- Check there isn't already a PR for the branch (`gh pr view`); if there is, push to it instead of opening another.
- **Title:** Conventional Commits, as in step 3 (squash merges use it as the commit message).
- **Description:** use the repo's PR template if it has one; otherwise:

```markdown
## Summary
What changed and why (1-3 sentences).

## Linked issue
Fixes #123   <!-- or why there is none, e.g. hotfix -->

## Changes
- ...

## How it was tested
- ...

## Breaking changes
None   <!-- or what breaks and how to migrate -->
```

  End it with any attribution line the session asks for.
- Create it with `gh pr create --base <base> --title "<title>" --body-file <file>` (write the body to a temp file to avoid quoting issues). Open it as a draft (`--draft`) if CI hasn't run or the work isn't ready for review.

## 6. Before calling it done

- [ ] Title follows Conventional Commits
- [ ] Linked issue (or the reason there is none)
- [ ] What changed and why
- [ ] How it was tested
- [ ] Tests included
- [ ] Docs updated if behavior or an API changed
- [ ] Breaking changes called out with migration notes
- [ ] CI green (check with `gh pr checks`; mark ready for review only once it is)

Report to the user: branch name, commit hash(es), and the PR URL.
