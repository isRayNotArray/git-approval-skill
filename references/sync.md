# Sync: pull, catching up with the base branch, conflicts

Read this before `git pull`, before bringing a moved base branch into your branch, and whenever a merge or rebase stops with conflicts.

## 1. Pull

- Pull the current branch from its own remote branch, fast-forward only: `git pull --ff-only origin "<branch>"`. It only moves your branch forward and never creates a merge commit.
- Name the remote branch as shown. A plain `git pull` follows the upstream, and a branch created without `--no-track` has the base branch as its upstream: the pull would bring `develop` in without asking.
- If it refuses, your branch and `origin/<branch>` have diverged. Compare both sides and ask, as in `references/push.md` section 1.
- Never let a pull merge or rebase on its own (`git pull --no-ff`, `git pull --rebase`) without approval.

## 2. Catching up with the base branch

When the base (`develop` or `main`) has moved on: before opening a PR, when the PR reports conflicts, or when the user asks.

1. **Clean tree first.** A rebase or merge on a dirty tree aborts or mixes changes. Ask what to do with uncommitted work: **Commit it** (the normal flow, `references/commit.md` section 4) / **Stash it** (`references/undo.md` section 4) / **Cancel**.
2. **See how far behind you are:**

   ```bash
   git fetch origin
   git log --oneline "HEAD..origin/<base>"    # new on the base, missing here
   ```

3. **Pick the method by PR state** (`gh pr list --head "<branch>" --state open`):

   | State | Method | Why |
   | --- | --- | --- |
   | No open PR | `git rebase "origin/<base>"` | Keeps history linear while only you use the branch |
   | Open PR | `git merge --no-edit "origin/<base>"` | No force push during review, so review comments stay attached to their lines |

4. **Tell the user and ask.** Say the method, how many base commits come in, and what happens afterwards:
   - merge, with an open PR: **Merge and push** (updates the PR) / **Merge only** / **Cancel**;
   - rebase: **Rebase** / **Cancel**. If the branch is already pushed, say that publishing the result takes a force push, which gets its own check.
5. **Run it**, resolving conflicts per section 3.
6. **Push only if that was chosen or asked for:**
   - after a merge: a normal push;
   - after a rebase of an already pushed branch: the risk check in `references/push.md` section 3.

## 3. Conflicts

1. **List the conflicted files:** `git diff --name-only --diff-filter=U`.
2. **Understand both sides before editing.** `git diff` shows both versions of each conflict, and `git log --oneline --merge -- "<file>"` lists the commits involved. If an older git rejects `--merge` during a rebase, use `git show REBASE_HEAD -- "<file>"` (your commit being replayed) and `git log --oneline -5 HEAD -- "<file>"` (the base side).
3. **Never resolve a whole file by picking one side** (`git checkout --ours/--theirs`, `-X ours/theirs`) unless the user approves it for that file. Picking a side silently throws away the other side's work.
4. **Trivial conflicts** (both sides added different imports or list entries, formatting only): resolve them keeping both sides, and say what you did.
5. **Real conflicts** (both sides changed the same logic): show both versions and your proposed resolution, and ask.
6. **Check the result.** No conflict markers left: both `git diff --check` and `git diff --cached --check` print nothing (after `git add`, only the second one still sees them). Then run the project's tests or build if available.
7. **Continue without an editor:** `GIT_EDITOR=true git rebase --continue`, or `git commit --no-edit` for a merge. Git's default merge message is fine; the validator skips merge commits.
8. **Aborting** (`git rebase --abort`, `git merge --abort`) throws away every resolution made so far. Ask before aborting.

During a rebase, "ours" is the base and "theirs" is your branch — the reverse of a merge. Name the actual branches when you explain a conflict, never just "ours" and "theirs".
