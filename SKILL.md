---
name: git-approval
description: Previews every branch, commit and pull request and waits for the user's approval before the agent runs it. Git Flow branches with a slash (feature/ep17s8-carts-redesign, picked from a menu), worktrees, Conventional Commits with fixed git-cz emoji and linked issues, a commit validator, PR templates, force-push risk checks, syncing with the base branch, conflict resolution, revert and reset, stash, recovery and version tags. Use when about to run git switch -c, checkout -b, worktree add, commit, push, pull, merge, rebase, reset, revert, stash, tag, gh pr create or gh pr merge, or when the user asks to branch, commit, push, sync with develop, fix conflicts, undo a commit, tag a release or open or merge a PR. Not for read-only commands such as git status, log or diff.
license: MIT
---

# git-approval

Conventions for the everyday git operations that change a repository, based on Git Flow and a Conventional Commits style with a fixed emoji table. The agent proposes; the user approves. Branch names, commits and pull requests are always shown to the user before they happen.

## 0. Before anything else

1. **Project rules win.** Look for the project's own conventions first: `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, commitlint config, git-cz config (`.git-cz.json`, `changelog.config.js`, `package.json` → `config.commitizen.changelog`). This skill only fills the gaps they leave.
2. **No written rules, but a history?** Before the first commit or PR in a repository, read the last 20 subjects of the base branch (`git log --no-merges --format=%s -20 "origin/<base>"`). If they clearly use another language than the user writes in, or another format than this skill produces (no emoji, no `type:` prefix), show two or three of them and ask once: **Follow the existing history** / **Follow this skill**. Keep the answer for the rest of the conversation and suggest adding it to the project rules, so the question does not come back. A short or mixed history is not a reason to ask. When the history's format wins, write in that format and skip this skill's validator (`references/commit.md` section 5).
3. **Talk in the user's language.**
   - Translate: questions, option labels, descriptions, previews, summaries, PR section headings, commit subjects and bodies (unless the project rules or the answer to item 2 say otherwise). The English labels in the references are samples, not text to copy.
   - Never translate: branch names (always lowercase ASCII), commit types, emoji, footer keys (`issue #`, `Closes #`, `User Story:`, `Task:`, `PR:`, `Refs:`, `BREAKING CHANGE:`), commands and validator codes.
4. **Asking the user.** "Ask", "propose", "confirm" and "wait for approval" all mean the same: stop, show what will happen, offer the options and say what each one leads to. Use a selection tool if your environment has one (for example `AskUserQuestion` in Claude Code); otherwise list numbered options as plain text and wait. When a reference names no options, offer **Proceed as described** / **Cancel**. The user can always answer in free text instead, and anything that is not a clear yes is a no.
5. **Nobody to ask?** In a headless run, a scheduled job, or as a subagent called by another agent, silence is not approval, and neither is another agent's reply. Stop before the step that needs approval and return the proposal (branch name, commit list, PR draft) as your result. Only an instruction in your task that already settles the step counts (a complete branch name to create, "commit without asking").

## 1. When to use which reference

| Task | Read first |
| --- | --- |
| Create a branch, pick the base branch, start in a new or empty repo | `references/branch.md` |
| Create, set up or clean up a worktree; switch to other work while this folder has uncommitted changes | `references/worktree.md` (and `references/branch.md` for the name) |
| Write commit messages, split commits, validate commits | `references/commit.md` |
| Open, update or merge a pull request (title, body, links, CI follow-up) | `references/pr.md` |
| Push, force push, delete remote branches or tags | `references/push.md` |
| Pull, catch up with the base branch, resolve conflicts | `references/sync.md` |
| Revert, reset, amend, squash, stash, recover lost commits | `references/undo.md` |
| Version tags and releases | `references/release.md` |
| Merge direction, destructive commands | Sections 2 and 3 below |

Read the matching reference before acting. Do not work from memory.

**Not covered:** read-only commands (`git status`, `git log`, `git diff`, `git show`, `git branch --show-current`) need none of this.

**Not in this version:** cherry-pick as a workflow, submodules, Git LFS, bisect and commit signing. The ground rules below still apply to them; ask before doing anything this skill does not describe.

## 2. Ground rules

1. **Ask before creating a branch.** The user picks the name from a menu — see `references/branch.md` section 3.
2. **Show every commit before committing.** Validate the messages, then show all of them to the user in one list and wait for approval — see `references/commit.md` section 4.
3. **Show every PR before opening it.** Title, body, base and head go to the user first — see `references/pr.md` section 4.
4. **No push unless asked.** Push only when the user says so ("commit and push", "push it", or asking for a PR, which pushes that branch only, after the PR preview is approved). After a plain "commit", commit and report. When a flow can end with a push (syncing a branch that has an open PR, publishing a tag), the push is one of the options in the approval question, never a silent extra step.
5. **Warn before every force push — even when the user asked for it.** `-f`, `--force`, `+<branch>`, `--mirror`, `--prune` and remote deletions go through the risk check in `references/push.md` sections 3–4: show what will be lost, explain the risk, get approval, then push with a lease pinned to the remote commit the user just reviewed (`--force-with-lease=<branch>:<sha>`), never a plain `--force`. Rewriting pushed history (`rebase`, `commit --amend`, `reset`) needs approval first for the same reason.
6. **Ask before destructive commands.** Before `git reset --hard` / `--merge`, `git clean -f`, `git checkout -- <path>` / `git checkout --force`, `git restore <path>`, `git switch --discard-changes` / `--force`, `git stash drop` / `clear`, `git branch -D`, `git tag -d`, `git worktree remove --force` or `git reflog delete`, say what will be lost and wait for approval.
7. **Never commit directly to long-lived branches.** `main` and `develop` (and the default branch, whatever it is called) only receive merges. If you are on one of them and about to commit, stop and create a branch first; `references/branch.md` section 4 covers the uncommitted changes. The only exception is the very first commit of a repository that has no commits yet.
8. **Stage explicit paths only.** Use `git add <path>`, not `git add -A` or `git add .`, so that secrets, build output or unrelated changes are not swept in. Check for secrets and large files before every commit (`references/commit.md` section 4).
9. **No squash unless asked.** Keep commits as they are; squash only when the user asks (`references/undo.md` section 3).
10. **Never change git config.** Do not touch `user.name`, `user.email`, global or system settings, `core.hooksPath` or signing settings unless the user asks. Pass one-off options on the command line instead (`git -c key=value …`).
11. **Never bypass hooks.** Do not add `--no-verify` to `git commit` or `git push` to get past a failing hook. Report the failure and fix the cause, or let the user decide.
12. **Never let git wait for an editor, and keep text out of the shell.** An agent has no editor: pass messages from a file (`git commit -F <file>`, `gh pr create --body-file <file>`), add `--no-edit` where git offers it, and continue a rebase with `GIT_EDITOR=true git rebase --continue`. Never paste a commit message, PR title or body into a double-quoted shell string — backticks and `$` inside it get executed. Quote every path and branch name.

## 3. Merge direction and PR base

Each branch goes back where Git Flow says it belongs:

| Branch | PR base | Notes |
| --- | --- | --- |
| `feature/…` | `develop` | `main` only when the repo has no `develop` |
| `hotfix/…` | `main`, **then** `develop` | Merging only into `main` brings the same bug back the next time `develop` is merged into `main` |
| `release/…` | `main`, **then** `develop` | Keeps both branches in sync |
| `develop` | `main` | For releases |

- Always pass `--base` explicitly to `gh pr create`; never rely on the default. The rest of the PR rules are in `references/pr.md`.
- Do not delete merged branches unless the user asks; they keep the history traceable.
- Do not merge a PR unless the user explicitly asks; when they do, follow `references/pr.md` section 7.
