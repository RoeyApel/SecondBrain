---
name: commit-pr-standards
description: The standards for commits, pushes and pull requests in any repository - what must be checked before committing, branch names, Conventional Commits messages, safe pushing, PR base branch, title, linked issue and description, and the checklist a PR must pass. Use whenever writing a commit message, naming a branch, pushing, writing a PR title or description, or reviewing whether a commit or PR is ready. commit-push-pr follows these standards when it does the work.
---

# Commit, Push and PR Standards

What a good commit, push and PR look like. The `commit-push-pr` skill does the work; this skill says what "right" means.

## Precedence
1. The user's explicit instructions.
2. The repository's own `CONTRIBUTING.md`, PR template (`.github/pull_request_template.md` or similar), `CLAUDE.md` or `AGENTS.md`.
3. These standards.

They fill the gaps and never override the first two.

## 1. Before committing
- Every change in the commit belongs to it: no debug output, stray files or unrelated edits.
- Never commit secrets (`.env`, credentials, local settings). Warn the user if they ask to.
- The change includes tests. The README or docs are updated when behavior or an API changed.
- The project's build, lint and tests were run locally when possible, and failures are reported honestly.

## 2. Branch
- Every issue has exactly one branch of its own. Never put one issue's changes on another issue's branch, and never reuse an existing branch for a new issue. Follow-up work on an issue (review fixes, extra commits) stays on its branch and goes to its existing PR.
- Never commit straight to the default branch (`main`/`master`/`develop`).
- Name the branch by the repo's convention (look at existing branches and the guidance files). Otherwise use `fix/<issue>-<slug>` for bugs and `feat/<issue>-<slug>` for features (`docs/`, `chore/`, `refactor/` likewise), dropping `<issue>-` when there is none.
- An auto-generated branch name (e.g. `claude/<slug>-<random>`) is renamed to that convention before the first push, without asking. The new name must not be used already, locally or on `origin`.

## 3. Commits (Conventional Commits)
- Stage files explicitly (`git add <paths>`, not `git add -A` blindly). Prefer one commit per logical step over one giant commit.
- Never skip hooks (`--no-verify`) or signing. If a pre-commit hook fails, fix the cause and make a new commit; don't amend unless the user asks.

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
- Use the body for the *why* when it isn't obvious from the title. Reference the issue in the body or footer (`Fixes #123`, `Refs PROJ-45`; `Fixes owner/repo#123` for an issue in another repo).
- **Breaking changes:** append `!` after the type/scope, or add a `BREAKING CHANGE:` footer saying what breaks and how to migrate.
- End the message with any attribution lines the session asks for.

**Examples:** `feat(auth): add login screen` · `fix(api): return 404 when ride is missing` · `feat(api)!: email the customer when a product ships`

## 4. Push
- Never force-push a shared branch. If a push is rejected, rebase on the remote (`git pull --rebase`) and retry; stop and report on conflicts.
- `--force-with-lease` only on your own branch and only when the user agreed (e.g. after a rebase they asked for).

## 5. Pull requests
- **Linked issue:** every PR links its issue. If there is none (other than a critical hotfix), tell the user and offer to draft one; don't open issues unasked.
- **Base branch:** what the user said, then the guidance files, then the branch recent PRs target, then the default branch. Ask if they disagree.
- **One PR per branch:** if the branch already has a PR, push to it instead of opening another.
- **Title:** Conventional Commits, as in section 3 (squash merges use it as the commit message).
- **Draft** when CI hasn't run or the work isn't ready for review.
- **Description:** the repo's PR template if it has one; otherwise:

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

## 6. PR checklist
- [ ] Title follows Conventional Commits
- [ ] Linked issue (or the reason there is none)
- [ ] What changed and why
- [ ] How it was tested
- [ ] Tests included
- [ ] Docs updated if behavior or an API changed
- [ ] Breaking changes called out with migration notes
- [ ] CI green before it is marked ready for review
