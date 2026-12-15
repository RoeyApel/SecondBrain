---
name: save-skill
description: Install or create an agent skill at user level and back it up to the SecondBrain Obsidian vault. Puts the skill folder in ~/.agents/skills/<name>, links it into ~/.claude/skills so Claude Code loads it, copies the identical folder to SecondBrain/Skills, then commits and pushes the vault to GitHub. Use whenever a skill is created, written, edited or installed, not only when the user asks to install one - including skills Claude writes itself or builds with skill-creator ("make a skill for X", "turn this into a skill", "install this skill", "update my X skill", "save this skill to my second brain"), whether it comes from a GitHub repo, a local folder, a pasted SKILL.md or one just written.
---

# Save Skill

This is where every skill ends up, whether the user asked to install one or Claude just created or edited one (by hand or with skill-creator). Never leave a new or edited skill only in the scratchpad, a project's `.claude/skills`, or `~/.claude/skills` as a plain folder.

Every skill lives in two places that must stay byte-identical:

| Where | Path |
|---|---|
| User-level install (source of truth) | `~/.agents/skills/<name>/` |
| Claude Code entry (link, not a copy) | `~/.claude/skills/<name>` → `~/.agents/skills/<name>` |
| Backup in the vault | `<vault>/Skills/<name>/` (or a category subfolder, see step 3) |

## Find the vault
The vault is a git repo in a folder named `SecondBrain` whose `origin` is `github.com/RoeyApel/SecondBrain`, branch `main`. The folder is in a different place on each computer, so never assume a path: find it before step 3 and use it as `<vault>` in steps 3-4.

```bash
for d in "$SECONDBRAIN_VAULT" ~/GitProjects/SecondBrain ~/Obsidian/SecondBrain ~/Documents/SecondBrain; do
  [ -n "$d" ] && git -C "$d" remote get-url origin 2>/dev/null | grep -qi 'RoeyApel/SecondBrain' && { echo "$d"; break; }
done
```

- If it prints nothing, search: `find ~ -maxdepth 4 -type d -name SecondBrain -not -path '*/AppData/*' -not -path '*/node_modules/*' 2>/dev/null`, and use the first result whose `origin` matches the same way.
- If that finds nothing either, ask the user where the vault is; never clone a fresh copy.
- Shell variables don't carry over between commands, so write the printed path into the later commands.
- To pin the location on a computer, set the user environment variable `SECONDBRAIN_VAULT` to the vault path; it is checked first.

## 1. Get the skill
- **GitHub repo or skills.sh name**: prefer `npx skills add <owner/repo> --skill <name> -g -y`. It installs to `~/.agents/skills/<name>`, links it for agents and records it in `~/.agents/.skill-lock.json`. If the CLI fails, clone to the scratchpad and copy the skill folder (the one holding `SKILL.md`) yourself.
- **Local folder, pasted text or a new skill**: write it to `~/.agents/skills/<name>/`. When creating a skill (including with skill-creator), write it there from the start rather than drafting elsewhere and copying later; any evals or test workspaces stay in the scratchpad. A new skill needs frontmatter with `name` (kebab-case, same as the folder) and a `description` that says what it does and when to use it.
- Copy the whole folder: `SKILL.md` plus any `references/`, `scripts/` or `assets/`. Skip junk such as `.DS_Store`, `.git` or `node_modules`.
- Read every file before installing a skill from someone else; stop and tell the user if a script does something unexpected (network calls, deleting files, touching credentials).
- If `~/.agents/skills/<name>` already exists, say so and confirm before overwriting, unless the user asked to update it.
- **Editing an existing skill**: edit it in `~/.agents/skills/<name>/` (the `~/.claude/skills` entry is just a link), then do steps 3-4 so the vault copy matches. Commit message: `Update <name> skill`.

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
diff -r ~/.agents/skills/<name> "<vault>/Skills/<path>/<name>" && echo identical
```

## 4. Commit and push the vault
```bash
cd "<vault>"
git pull --rebase --autostash
git add "Skills/<path>/<name>"
git commit -m "Add <name> skill"   # "Update <name> skill" when it already existed
git push
```
- Stage only the skill folder; leave the user's other vault changes alone.
- If the pull hits conflicts or the push is rejected, stop and report; never force-push.

## 5. Report
Tell the user, in a few lines: where the skill was installed, the vault path, the commit hash, and that it was pushed. Mention that a new Claude Code session (or `/reload`) is needed before the skill shows up.
