# Install / Sync the DataFlex Review skill

Copy this prompt into your coding agent when you want it to install the DataFlex Review skill from this repository.

---

Install the DataFlex Review skill from this repository into my agent setup. Use the current agent platform when known, or an explicitly requested target. Ask only for information you cannot determine. Do not execute any script from the source repository. Do not edit, commit, or push changes to the source repository.

## 1. Find the source

- The source root is the repository containing this prompt and a `SKILL.md` at its root. If I provide only a repository URL, clone it into a new empty checkout; because installation copies files, the clone can be removed after installation.
- This repository is a single skill: the skill is the repository root, and its install name is the `name` in the `SKILL.md` front matter (`dataflex-review`). Do not ask which skill to install.
- The skill consists of `SKILL.md`, `README.md`, `REVIEW-GUIDE.md`, `agents/`, `assets/`, and `references/`.
- Do not install repository tooling: `.git/`, `.gitignore`, `IdeSrc/`, and `INSTALL-PROMPT.md`.

## 2. Resolve choices before changing targets

- Use an explicitly requested platform. Otherwise, use the current agent platform when known; ask me to choose only if the current platform cannot be identified or the requested target is ambiguous.
- Ask only for missing information, and wait for my answer before inspecting or modifying installation targets. Default scope is user-level. For project-level installation, ask for the project path and use only a documented platform location; never write into the source repository or guess a path.

## 3. Resolve the selected target path

Use the selected platform's existing configuration and documented environment overrides. The target is `<skills directory>/dataflex-review/`, with `SKILL.md` directly inside it (never nested one level deeper).

| Platform | Skills directory |
|---|---|
| Codex CLI | `~/.agents/skills/` |
| Claude Code | `$CLAUDE_CONFIG_DIR/skills/`, or `~/.claude/skills/` |
| omp | `~/<PI_CONFIG_DIR>/agent/skills/` (default `~/.omp/agent/skills/`); named profiles use `profiles/<profile>/agent/skills/` |
| OpenCode | `$XDG_CONFIG_HOME/opencode/skills/`, `~/.config/opencode/skills/`, and [`.opencode/skills/`](https://opencode.ai/docs/skills/) |
| Codex CLI (deprecated; inspect only) | `~/.codex/skills/` |

- Expand the home directory and documented overrides from the current environment. `PI_CODING_AGENT_DIR` changes omp's default-profile location only; `OMP_PROFILE` takes precedence over `PI_PROFILE`. On Windows, use `OMP_PROFILE=default` to explicitly select the default profile when `PI_PROFILE` is also set.
- Do not edit project or user instruction files such as `AGENTS.md` or `CLAUDE.md`; do not add always-on rules.
- Check other supported agents' user-level roots for copies of the skill. Report copies outside the selected platform, but do not modify them unless I selected those platforms too.
- Also inspect deprecated Codex `~/.codex/skills/`. Report copies there as legacy; never install, update, or delete them.
- Also look for the former name `dataflex-security-review` in every root above. Report it as the previous name of this skill and recommend removing it, but do not delete it without my approval; if I approve, back it up first.

## 4. Compare before writing

Install by copying the skill files listed in section 1 with filesystem tools. Do not create symlinks or junctions.

| Target state | Action |
|---|---|
| Missing | Install the complete skill. |
| Identical | Skip and report `up to date`. For text comparisons, strip a UTF-8 BOM and normalize CRLF to LF; compare binary files byte-for-byte. |
| Matches an earlier committed version of its corresponding source file | Outdated. Verify read-only with `git log --format=%H -- <path>` and `git show <hash>:<path>`; back up first, then update. |
| Differs and matches no committed source version, or source history is unavailable | Locally modified. Do not overwrite. Show a short diff and ask once: update, keep, or save mine in the timestamped backup. Default to keep. |

- Make the locally-modified choice for the whole skill. If I choose `save mine`, preserve the current target files in the timestamped backup tree, then install the source version. Never store a backup inside an agent skills directory.
- Check the target folder for extra files. Leave them untouched and report them as local additions.
- If the target skill path is a symlink or junction, inspect its target; do not follow or replace an unexpected link without my approval.
- Back up every existing file you will replace or delete to `~/.ai-skills-backup/<YYYY-MM-DD_HH-MM>/<same relative path>`. Keep backups outside all skills directories. If a backup cannot be created, stop before writing.

## 5. Write the skill

- Create only the selected platform's missing target directories.
- Write updated text as UTF-8 without BOM and with LF line endings. Keep binary files byte-identical to the source.
- Do not modify files for unselected platforms. Preserve all files outside the selected skill target.

## 6. Report

Return a table with one row per platform: skill, action (`installed`, `updated`, `up to date`, `kept local changes`, or `skipped`), and target path. Also report backups, local additions, copies found in other agent roots, and any former-name copy. Recommend restarting the selected agent or reloading its skills. Never claim success unless filesystem checks confirm the target contents.
