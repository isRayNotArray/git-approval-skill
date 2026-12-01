# git-approval

An agent skill for git: your AI coding agent previews every branch, commit and pull request and waits for your approval before running it — with Git Flow branch naming, worktrees, Conventional Commits with fixed git-cz emoji, a commit validator and PR templates.

> **繁體中文簡介**：給 AI coding agent 用的 git 操作規範。開分支、commit、開 PR 之前，AI 一定先把內容給你看，你同意才動手。分支照 Git Flow 用斜線分種類，commit 用 Conventional Commits 加固定的 git-cz emoji，另外包含 worktree、PR 範本，以及一支零依賴的 commit 驗證器。skill 本身用英文撰寫，執行時會跟著你使用的語言發問、寫 commit。

## What the agent does

| Step | What you see | What happens after you approve |
| --- | --- | --- |
| Create a branch | A menu of real branch names, e.g. `feature/ep17s8-carts-redesign`, `feature/ep17s8`, `feature/carts-redesign`, or your own | The branch is created from the right base (`develop` or `main`) |
| Create a worktree | A suggestion and why | The worktree is created under `../worktrees/<repo>/`, dependencies installed; ignored files like `.env` are only copied if you say so |
| Commit | Every planned commit at once: full message and files | The commits are created and validated; nothing is pushed unless you ask |
| Open a PR | Base, head, title, the full body and how many commits get pushed | The branch is pushed, the PR is opened and CI is checked once |
| Force push | The remote commits that would be lost and who wrote them | A push pinned to the commit you just reviewed; it fails if anyone pushed in between |

Ground rules the agent follows:

- Branches use Git Flow types with a slash: `feature/`, `hotfix/`, `release/`. Release and hotfix branches can be named after their version: `release/v2.19.0`.
- Commit headers use `{type}({scope}): {emoji} {subject}` with a fixed emoji per type (`feat: 🎸`, `fix: 🐛`, `docs: ✏️` …).
- The footer links the work: `issue #2`, `User Story: <url>`, `Task: <url>`, `PR: #15`, `Refs: <url>`. `Closes #2` only after asking.
- No AI attribution: no `Co-Authored-By: <AI tool>`, no session trailers, no links to AI chats.
- No direct commits to `main` or `develop`: the agent asks for a branch first.
- No push, history rewrite or destructive command without approval.
- Force pushes always get a risk check first, even when you ask for `push -f`: the agent lists the remote commits that would be lost and who wrote them, then uses `--force-with-lease=<branch>:<sha>` pinned to what you reviewed instead of a plain `--force`.
- Without anyone to ask (headless runs, subagents), the agent stops and returns its proposal instead of going ahead.
- Project rules (`CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, commitlint or git-cz config, PR templates) always win.

## Install

Clone the repo into your agent's skills folder. The folder name should be `git-approval`, matching the skill name.

```bash
# Claude Code
git clone https://github.com/israynotarray/git-approval-skill.git ~/.claude/skills/git-approval

# Codex and other agents that read ~/.agents/skills
git clone https://github.com/israynotarray/git-approval-skill.git ~/.agents/skills/git-approval
```

Requirements: Node.js 18 or later for the validator, and the GitHub CLI (`gh`) for pull requests. Branches, commits and pushes work with any git host.

## Use

Start a new agent session and ask for git work the way you normally do: "create a branch for the cart redesign", "commit this", "open a PR". The agent loads the skill when it is about to change the repository, shows you what it plans to do, and waits for your answer.

Good to know before you install it:

- **It applies to every repository** the agent works in. To use it in one project only, clone it into that project's own skills folder instead (for Claude Code: `.claude/skills/git-approval`).
- **Your project's rules win.** If a project works differently (another commit format, no Git Flow, another language), say so in its `CLAUDE.md`, `AGENTS.md` or `CONTRIBUTING.md` and the agent follows that.
- **`ep17s8` means Epic 17, Sprint 8.** Teams that do not number their Epics and Sprints simply pick the topic-only name, `feature/carts-redesign`.
- **No emoji?** Add a `.git-cz.json` with `{ "disableEmoji": true }` to the project.
- **Language.** Questions and commit messages follow the language you write in. Branch names, commit types and footer keys stay in English. If a repository's existing commits are written in another language or format, the agent asks once which one to follow.

## Commit validator

`scripts/validate-commit.mjs` has no dependencies and works as a standalone tool or a `commit-msg` hook. Run it inside your own project, pointing at the installed skill:

```bash
V=~/.claude/skills/git-approval/scripts/validate-commit.mjs
node "$V" -m 'feat: 🎸 add file upload'   # a message before committing
node "$V" --last 3                        # the last 3 commits
node "$V" origin/develop..HEAD            # every commit on this branch
```

As a `commit-msg` hook, save this as `.git/hooks/commit-msg` and make it executable (`chmod +x`):

```sh
#!/bin/sh
exec node ~/.claude/skills/git-approval/scripts/validate-commit.mjs -f "$1"
```

It checks the header format, the type and emoji table, lengths, the blank line after the header, AI tool trailers and links to AI chats. It does not check language, so subjects can be written in any language.

A git-cz config (`.git-cz.json`, `changelog.config.js` / `.cjs` / `.json`, `package.json` → `config.commitizen.changelog`) overrides the defaults automatically. Two things differ from git-cz itself, because this script runs before every commit, in any repository:

- **Config files are read, never run.** A `changelog.config.js` has to be plain data (`module.exports = { … }` with strings, numbers, booleans, arrays and objects; comments and trailing commas are fine). One that uses `require()`, functions or spread cannot be read: the validator stops with a config error instead of guessing. Put a `.git-cz.json` beside it (it is read first), or pass `--no-project-config` to use the defaults.
- **Two places only:** the repository root, then your home folder. Folders in between are not read; the validator names any config it skipped there.

Run the tests with `node --test scripts/*.test.mjs`.

## Structure

```text
SKILL.md                  entry point: ground rules and which reference to read
references/branch.md      branch types, naming, the naming menu
references/worktree.md    when, where, setup and cleanup
references/commit.md      message format, footer links, approval flow, validator
references/pr.md          title, body template, approval, CI follow-up
references/push.md        normal pushes, force-push risk check, remote deletions
references/sync.md        pull, catching up with the base branch, conflicts
references/undo.md        revert, reset, amend, squash, stash, recovery
references/release.md     version tags
scripts/                  commit validator and its tests
```

## Background

The conventions come from two articles (in Traditional Chinese) on [Git Flow and commit messages](https://israynotarray.com/git/20200914/1124442109/) and [git-cz](https://israynotarray.com/git/20221115/721294310/).

## License

[MIT](LICENSE)
