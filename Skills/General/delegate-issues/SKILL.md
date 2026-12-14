---
name: delegate-issues
description: Work on two or more issues in parallel by giving each issue its own sub-session, in its own worktree and branch, while this session supervises - reads every issue, checks for existing work, starts one session per issue with a complete brief, verifies each result and reports one summary per issue. Nothing is committed until the user says so. Use when the user gives two or more issue links or numbers to fix or work on at the same time ("fix these issues", "work on 364 and 377 in parallel", "split these bugs into sessions", "delegate these issues"). For a single issue use fix-bug-issue directly instead.
---

# Delegate Issues

This session is the supervisor. The supervisor plans, starts, checks and reports; it never fixes code itself.

## Rules
- **One issue, one session, one worktree, one branch.** Never run two attempts at the same issue in parallel, and don't also work on an issue yourself.
- Each issue gets its own git worktree, because parallel work can't share one checkout. No session works in the main checkout or in another issue's worktree.
- Never put one issue's changes on another issue's branch, and never reuse an existing branch for a new issue.
- Follow-up work on an issue (questions, review fixes, extra commits) goes to that issue's session, worktree and branch, and to its existing PR.

## 1. Read every issue
- Read each one: `gh issue view <link> --comments` (or the tracker's tools).
- For each issue, write down **all** its requirements: the expected behavior, the reproduction steps and every acceptance criterion or edge case it mentions. The sub-session gets this whole list.
- Read the project's guidance (`CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`) for the base branch and conventions, and work out the base branch per repo as `fix-bug-issue` describes. Ask the user if it's unclear.
- Skip issues that are not work for code (feature requests that need a decision, duplicates, already fixed) and tell the user why.

## 2. Check the issues are independent
Two sessions must never change the same files at once.
- If two issues likely touch the same code, or one depends on the other, tell the user and suggest either running them one after another or giving both to one session as one task. Don't start them in parallel.
- If unsure, say so and let the user decide.

## 3. Check for existing work
Before starting anything, look for work that already exists for each issue:

```bash
git worktree list
git branch -a --list "*<issue>*"
```

Search by the issue number (e.g. `*364*`) and, when the branch might not carry the number, by a word from its title. Check the linked sessions too.

- **A session is already working on the issue:** leave it to that session.
- **A worktree or branch for the issue exists:** send the brief to the session that owns it (if one is linked), or start the new session in that worktree. Ask the user if it isn't clearly the same work.
- **Nothing exists:** start a session with a new worktree (step 4).

## 4. Start one sub-session per issue
- In the Claude desktop app use `start_session` with `initiation: "user_asked"`, `context: "fresh"`, `use_worktree: true`, `source_branch` set to the base branch and `branch_name` as `commit-pr-standards` says (e.g. `fix/<issue>-<slug>`). The app creates the worktree and branch. Start them all in one message, after one line saying what each will do.
- Elsewhere, create each worktree yourself (`git fetch`, then `git worktree add <path> -b <branch> origin/<base>`) and give its absolute path in the brief.
- Without sub-sessions (other clients), don't fall back to doing the work here or in one shared folder: tell the user and ask how to proceed.

**Brief for each session** (it has not seen this conversation, so it must stand alone):

```
Fix issue <link> - <title>.
Repo: <repo>, base branch: <base>. You are in your own worktree on branch <branch>; do every change there.

Requirements (all must be met):
1. <requirement from the issue>
2. ...

Use the fix-bug-issue skill, but don't create another branch or worktree: use this one.
Do not commit, push or open a PR: the user decides when.
Done = root cause with file:line, the fix, a regression test (or why there is none),
build and tests run with results, and what you could not verify.
Only this issue: list anything else you find as a follow-up instead of fixing it.
```

## 5. Supervise
- Keep a status table, one row per issue: session link, branch, status (working / blocked / done / failed).
- Don't poll: the app tells you when a session ends a turn. Don't edit code in this session.
- **A session asks a question:** answer it if the issues or the user's words already answer it, otherwise ask the user and pass on their answer.
- **A session reports done:** its report is a claim, not proof. Check it in its worktree: read the diff (`git -C <worktree> diff`), make sure every requirement from the brief is covered, and run the tests if they're quick. If something is missing, send the session what's missing (`SendMessage` to its session id) instead of fixing it here.
- Follow-ups for an issue always go to that issue's session, never to a new one.

## 6. Report
When every session is done or stuck, give one summary:

| Issue | Session | Branch | Root cause | Change | Tests | Not verified |
|---|---|---|---|---|---|---|

- Say plainly that nothing is committed.
- List follow-ups the sessions found (separate bugs), without starting them.
- Committing, pushing and PRs happen only when the user says, each from that issue's own worktree and branch (never the main checkout), using `commit-push-pr`.
