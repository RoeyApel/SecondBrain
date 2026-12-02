<!--
  TEMPLATE: an agent instruction file for a dev team.

  How to use it:
  1. Save this as AGENTS.md in the repo root (shared by every AI assistant: Claude Code, Codex, Copilot, Cursor).
  2. Create CLAUDE.md containing one line, `@AGENTS.md`, plus anything only Claude Code needs.
     (Optional) .github/copilot-instructions.md can summarize this file for Copilot.
  3. Replace every <placeholder>. Delete any section that doesn't apply to you.
  4. Each developer can keep personal notes in CLAUDE.local.md (add it to .gitignore or .git/info/exclude).
  5. Keep this file short. Long reference material goes in docs/ and is linked from here,
     so the agent reads it only when the task needs it.

  Delete this comment block when you're done.
-->

# <Project name>

<One or two sentences: what the project is, and the architecture style. Example: "Web client for X. Feature-Sliced Design architecture.">

This file is the shared instruction set for every AI coding assistant (Claude Code, Codex, GitHub Copilot, Cursor, ...). `CLAUDE.md` imports it. Edit **this** file when the rules change, then update any pointer files the change affects.

## Start of every session

Read these before writing code. Treat them as binding:

1. `<docs/architecture.md>`: layers, folder structure, import rules.
2. `<docs/conventions.md>`: code style, naming, file size limits, testing.

**Don't read large reference docs at session start** (`<docs/domain-glossary.md>`, `<docs/roadmap.md>`). Search them for the part the task touches.

## Commands

<Replace with your own package manager and scripts.>

- `<pnpm dev>`: dev server on <http://localhost:3000>
- `<pnpm build>`: production build
- `<pnpm typecheck>`: type check
- `<pnpm lint>` / `<pnpm lint:fix>`: lint
- `<pnpm test>`: unit/component tests
- `<pnpm test:e2e>`: end-to-end tests

Before calling a change done, run `<typecheck>`, `<lint>` and `<test>`.

<If the full test suite is slow, say so, e.g.: "The full suite takes ~15 minutes: run it in the background and keep working. For fast feedback run `<pnpm test path>` on one area. A change isn't done until the suite has actually passed.">

## Project structure

```
src/
  <app/>        <bootstrap, providers, router>
  <pages/>      <route components>
  <features/>   <user actions>
  <entities/>   <domain models>
  <shared/>     <ui primitives, api client, utils>
```

<Import direction rule, if you have one, e.g.: "Imports go `app → pages → features → entities → shared`. Never import upward. Enforced by `<eslint-plugin-boundaries>`.">

## Key libraries

<List the stack so the agent doesn't bring in alternatives.>

- **<Framework + version>**
- **<Server state library>**
- **<Client state library>**
- **<Forms + validation>**
- **<Styling approach>**
- **<Test runner>** / **<E2E runner>**

Don't add a new dependency or tool that isn't listed here without asking.

## Standards

Team standards live in `<.github/standards/>`. Read the relevant file before writing or reviewing code in its area:

| Touching | Read first |
|----------|------------|
| <Components, styling, icons, loading/empty states> | `<standards/client.md>` |
| <Queries, mutations, caching> | `<standards/data-fetching.md>` |
| <Where state belongs> | `<standards/state.md>` |
| <Forms and validation> | `<standards/forms.md>` |
| <User-visible strings, translations> | `<standards/i18n.md>` |

## Hard rules (don't break without an explicit override from the user)

<Keep only the rules your team actually enforces. Examples that worked well for us:>

- No file over <400> lines. Split before submitting.
- No `any`. Use `unknown` and narrow it.
- All HTTP goes through `<shared/api/client.ts>`. No direct `fetch` in components.
- No `useEffect` for fetching or derived state.
- Named exports only.
- No comments unless the *why* is non-obvious.
- Add an `id` to every interactive element (for tests and automation).
- **Never invent server endpoints.** When data is needed, ask for the exact route and response shape.
- **No duplicated logic between surfaces** (e.g. desktop and mobile). Shared logic goes in a pure function or hook used by both.
- If something looks wrong or inconsistent, say so and ask before proceeding instead of guessing.

## Working style

These apply to every task. They favor caution over speed; use judgment on trivial changes.

### Think before coding

- State assumptions explicitly. If uncertain, ask.
- If several interpretations exist, present them. Don't pick one silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop, name what's confusing, and ask.

### Simplicity first

Minimum code that solves the problem. Nothing speculative.

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

### Surgical changes

Touch only what you must. Clean up only your own mess.

- Don't "improve" adjacent code, comments or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it. Don't delete it.
- Remove imports/variables/functions that **your** changes made unused; leave pre-existing dead code alone.

Every changed line should trace directly to the request.

### Goal-driven execution

Define success criteria, then loop until verified.

- "Add validation" → write tests for invalid inputs, then make them pass.
- "Fix the bug" → write a test that reproduces it, then make it pass.
- "Refactor X" → make sure tests pass before and after.

For multi-step tasks, state a brief plan (step → how you'll verify it) before starting.

## Porting from a legacy codebase (delete if not relevant)

The old code at `<../old-repo>` is a source of **business rules only**, not structure. Before porting a feature:

1. Map every file that touches it and confirm the list with the user.
2. If the same logic exists in more than one place, read all copies. They often diverge; note the differences and ask.
3. Files over ~500 lines mix concerns: split by concern before implementing.
4. If the old code has a bug, flag it. Don't copy it faithfully.
5. Never edit the old repo.

## Formatting

- `<.prettierrc>` is the single source of truth. Use the repo's installed formatter (`<pnpm exec prettier>`), not a global one or personal settings.
- Format only the files you changed: `<pnpm exec prettier --write <files>>`. Never reformat the whole repo unless asked.
- Don't change lint or formatter rules to make a check pass.

## Writing

<Team writing preferences, e.g.:>

- <No em dashes in strings, comments, docs, commits or PR descriptions.>
- <User-visible text always goes through the translation function.>

## Git

- Conventional commit messages: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`. Focus on *why*.
- Never commit `.env` or credential files.
- Commit or push only when asked. Branch first if on `<main/dev>`.
- PRs target `<dev>`.
- Never create a git worktree without explicit approval. Default to a branch in the current checkout.
