# Undo: revert, reset, amend, squash, stash and recovery

Read this before undoing or reshaping commits, or before parking unfinished work.

## 1. Two questions first

**What does "undo" mean here?** "I don't want that commit" can mean throwing the change away, or keeping the change and redoing the commit (another message, another split). If it is not clear, ask.

**Is the commit pushed?**

```bash
git fetch origin
git branch -r --contains <commit>    # any output → the commit is on the remote
```

| Situation | Use |
| --- | --- |
| On `main` / `develop`, or on a branch other people use | `git revert`: a new commit that undoes it (section 2). Never `reset` plus a force push |
| Pushed, on your own `feature/` branch | Ask **Revert** (keeps a record, no force push) / **Remove the commit** (rewrites the branch, then the force-push check in `references/push.md` section 3) |
| Not pushed, fix the last commit | `git commit --amend --no-edit`, or `git commit --amend -F "<message file>"` for a new message |
| Not pushed, redo the last few commits | `git reset --soft HEAD~<n>`, then commit again |
| Throw local changes away | Only with approval (`SKILL.md` section 2, rule 6), after saying what will be lost |

A new or changed message goes through the commit flow like any other (`references/commit.md` section 4).

## 2. Revert messages

`git revert` writes `Revert "..."`, which does not follow the commit format. Use `git revert --no-commit <commit>` and commit with the **original commit's type**:

```text
fix: 🐛 revert "add retry to the payment webhook"

- the retry sent duplicate emails
- This reverts commit 1a2b3c4.

issue #12
```

- Show it to the user like any other commit (`references/commit.md` section 4).
- On `main` or `develop`, do not revert in place (`SKILL.md` section 2, rule 7). Create a `hotfix/…` branch from `main`, or a `feature/…` branch from `develop`, with the menu in `references/branch.md` section 3; revert there and open a PR.
- A revert is a commit like any other: push it only when asked.

## 3. Squash and interactive rebase

- **Do not squash unless the user asks.** Separate commits keep history readable and make `git bisect` and `git revert` precise.
- When asked, squash only commits that are not pushed, or go through `references/push.md` section 3 afterwards.
- Prefer `git reset --soft <base-commit>` plus a new commit over `rebase -i`: an interactive editor cannot be driven reliably by an agent.
- The new message follows `references/commit.md` and is shown to the user before committing.

## 4. Parking unfinished work

- Prefer a normal commit of the unfinished state (same format and approval as any commit; say in the body that it is unfinished), or a worktree (`references/worktree.md`), over `git stash`: stashes are easy to forget and are not pushed anywhere.
- If you do stash, name it and tell the user it exists:

  ```bash
  git stash push -u -m "<what and why>"    # -u takes new, untracked files along
  git stash list
  ```

- `git stash pop` can stop with conflicts; resolve them per `references/sync.md` section 3. After a conflict git keeps the stash entry, so the work is still there if the resolution goes wrong.
- `git stash drop` and `git stash clear` delete work for good: ask first.

## 5. Recovering lost commits

After a bad reset, rebase or deleted branch, the commits are usually still in the reflog for a while.

1. Find them: `git reflog --date=relative`. For a branch that still exists, `git reflog show "<branch>"` is shorter; a deleted branch has no reflog of its own.
2. Show the user the entries that look right and confirm which one.
3. Recover onto a **new branch**, named with the menu in `references/branch.md` section 3: `git branch "<name>" <sha>`. Do not reset the current branch onto it.
4. Never run `git reflog expire`, `git reflog delete` or `git gc --prune=now` while recovering; they remove exactly what you are trying to save.
