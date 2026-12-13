---
name: install-skill
description: Install an agent skill at user level and back it up to the SecondBrain Obsidian vault. Puts the skill folder in ~/.agents/skills/<name>, links it into ~/.claude/skills so Claude Code loads it, copies the identical folder to SecondBrain/Skills, then commits and pushes the vault to GitHub. Use whenever the user wants to install, add, save, create or update a skill ("install this skill", "add a skill for X", "save this skill to my second brain"), whether it comes from a GitHub repo, a local folder, a pasted SKILL.md or one just written.
---

# Install Skill

Every skill lives in two places that must stay byte-identical:

| Where | Path |
|---|---|
| User-level install (source of truth) | `~/.agents/skills/<name>/` |
| Claude Code entry (link, not a copy) | `~/.claude/skills/<name>` → `~/.agents/skills/<name>` |
| Backup in the vault | `~/Obsidian/SecondBrain/Skills/<name>/` (or a category subfolder, see step 3) |

The vault is a git repo whose `origin` is `github.com/RoeyApel/SecondBrain`, branch `main`.

## 1. Get the skill
- **GitHub repo or skills.sh name**: prefer `npx skills add <owner/repo> --skill <name> -g -y`. It installs to `~/.agents/skills/<name>`, links it for agents and records it in `~/.agents/.skill-lock.json`. If the CLI fails, clone to the scratchpad and copy the skill folder (the one holding `SKILL.md`) yourself.
- **Local folder, pasted text or a new skill**: write it to `~/.agents/skills/<name>/`. A new skill needs frontmatter with `name` (kebab-case, same as the folder) and a `description` that says what it does and when to use it.
- Copy the whole folder: `SKILL.md` plus any `references/`, `scripts/` or `assets/`. Skip junk such as `.DS_Store`, `.git` or `node_modules`.
- Read every file before installing a skill from someone else; stop and tell the user if a script does something unexpected (network calls, deleting files, touching credentials).
- If `~/.agents/skills/<name>` already exists, say so and confirm before overwriting, unless the user asked to update it.

## 2. Link it for Claude Code
Skip if `~/.claude/skills/<name>` already points at the install. If a real folder (not a link) is there, ask before replacing it. Otherwise create a directory junction (symlinks need admin on this PC; junctions don't):

```powershell
cmd /c mklink /J "$HOME\.claude\skills\<name>" "$HOME\.agents\skills\<name>"
```

## 3. Copy it to the vault
- Pick the folder under `Skills/`: put it in an existing category (`Android`, `Full Stack`, `General`, ...) when it clearly fits, otherwise directly in `Skills/<name>/`. If the skill is already in the vault, update it where it is.
- Replace the vault folder with an exact copy of `~/.agents/skills/<name>/` (remove the old copy first so deleted files don't linger).
- Verify the copy is identical:

```bash
diff -r ~/.agents/skills/<name> ~/Obsidian/SecondBrain/Skills/<path>/<name> && echo identical
```

## 4. Commit and push the vault
```bash
cd ~/Obsidian/SecondBrain
git pull --rebase --autostash
git add "Skills/<path>/<name>"
git commit -m "Add <name> skill"   # "Update <name> skill" when it already existed
git push
```
- Stage only the skill folder; leave the user's other vault changes alone.
- If the pull hits conflicts or the push is rejected, stop and report; never force-push.

## 5. Report
Tell the user, in a few lines: where the skill was installed, the vault path, the commit hash, and that it was pushed. Mention that a new Claude Code session (or `/reload`) is needed before the skill shows up.
