# Push: normal pushes, force pushes and remote deletions

Read this before any `git push`. A push publishes work to everyone else, and some forms of it destroy work on the remote. Those forms always need a risk warning and explicit approval, **even when the user asked for them by name** (e.g. "just push -f").

## 1. Normal push

- Push only when the user asked (`SKILL.md` section 2), and only the current branch: `git push -u origin "<branch>"`.
- Never add `--all`, `--tags`, `--mirror` or extra refspecs unless the user asked for exactly that.
- **Rejected** (`fetch first` or `non-fast-forward`)? The remote branch has commits yours does not. Do **not** retry with force. Fetch and compare:

  ```bash
  git fetch origin "<branch>"
  git log --oneline "HEAD..origin/<branch>"     # A: on the remote, not in your history
  git log --oneline "origin/<branch>..HEAD"     # yours, not on the remote
  git log --format='%h %an %ar %s' --cherry-pick --right-only --no-merges "HEAD...origin/<branch>"   # B: remote changes you really do not have
  ```

  List B leaves out remote commits whose change you already have under a new hash, which is what a rebase or an amend produces.

  | What you see | Meaning | Do |
  | --- | --- | --- |
  | B has the same commits as A | Someone else pushed; you rewrote nothing | Ask **Rebase my commits onto the remote** (`git rebase "origin/<branch>"`; only unpushed commits move, so no force push follows) / **Merge** (`git merge --no-edit "origin/<branch>"`) / **Cancel**. Then push normally |
  | B is empty | Only your own rewritten history differs | Section 3 |
  | B is shorter than A, but not empty | You rewrote history **and** someone else pushed | Section 3; its step 6 offers to keep their commits |

## 2. Dangerous push forms

Each of these can make the remote lose commits, branches or tags. All of them go through section 3 or 4:

| Form | What it does |
| --- | --- |
| `git push -f`, `--force` | Replaces the remote branch with yours; commits only on the remote are lost |
| `git push origin +<branch>` | Same as `--force`, for that refspec |
| `git push --force-with-lease` | Safer force push, but still rewrites the remote branch |
| `git push --mirror` | Makes the remote match your local refs exactly: force-updates and **deletes** remote refs you do not have |
| `git push origin --delete <branch>`, `git push origin :<branch>` | Deletes the remote branch |
| `git push --prune` | Deletes remote branches that have no local counterpart |
| `git push origin --delete <tag>`, `git push origin :refs/tags/<tag>` | Deletes a remote tag |

## 3. When a force push is requested or needed

Never run it straight away. Go through these steps first.

1. **Name the target branch.** A force push always targets exactly one branch. Never force several refs at once.
2. **Long-lived branches get a hard stop.** If the target is `main`, `develop`, the default branch or a protected branch: warn that this rewrites history everyone builds on, suggest `git revert` instead, and continue only if the user confirms a second time **naming the branch** ("yes, force push main"). The user has to type that; never offer it as a menu option. Hosting-side branch protection may still reject the push; never try to work around that.
3. **Show what will be lost.** Fetch, note the remote commit this check is based on, and list what the push would remove:

   ```bash
   git fetch origin "<branch>"
   git rev-parse "origin/<branch>"               # note this hash: it is <seen> in step 7
   git log --format='%h %an %ar %s' --cherry-pick --right-only --no-merges "HEAD...origin/<branch>"   # changes that disappear
   git log --oneline "HEAD..origin/<branch>"     # every remote commit that gets replaced
   git log --oneline "origin/<branch>..HEAD"     # what replaces them
   ```

   The first list is what is really lost. Commits that only show up in the second list are older versions of commits you rewrote: say so, and do not present them as losses. Commits by anyone other than the user are the biggest risk; point them out by name.
4. **Check for an open PR** on the branch (`gh pr list --head "<branch>" --state open`). Rewriting it can detach review comments from their lines and restarts CI.
5. **Explain the risks** in the user's language, covering at least:
   - the changes from step 3 that exist only on the remote are lost;
   - everyone who already pulled the branch now has a diverged copy and must reset or rebase;
   - open PR reviews and CI runs are affected (step 4);
   - the replaced commits may be removed for good by garbage collection later.
6. **Ask.** Options: **Force push** (the safe form in step 7) / **Keep those commits first** (only when step 3 found changes that would disappear) / **Cancel**. To keep them, `git cherry-pick <hash>` each one onto the branch, oldest first (conflicts: `references/sync.md` section 3), then start again at step 3. If the goal is to undo something already pushed, suggest `git revert` instead of rewriting.
7. **Run the safe form only**, pinned to the hash from step 3:

   ```bash
   git push --force-with-lease="<branch>:<seen>" origin "<branch>"
   ```

   - The push goes through only if the remote branch is still exactly the commit the user just reviewed.
   - **Rejected with `stale info`?** Someone pushed after step 3. Stop, show the new remote commits and go back to step 3. Never escalate to `--force`.
   - Do not use a bare `--force-with-lease` without the hash. It trusts whatever the last fetch saw, including fetches an editor runs in the background, so it can overwrite commits nobody looked at.
8. **Plain `--force` or `+<branch>`** does nothing step 7 cannot do, except skip the check. Use it only if the user insists after hearing that, and say again what will be lost before running it.
9. **Report** the old and new remote tip (`<old>..<new>`) and what collaborators must do, e.g. `git fetch` and then `git reset --hard origin/<branch>` if they have no local work, or rebase their work onto the new branch.

## 4. Deleting remote branches and tags

- Delete only when the user asks. Show what is being deleted first — the branch tip and whether an open PR uses it, or the tag and the commit it points to — and wait for approval.
- Never delete `main`, `develop` or the default branch.
- Delete named refs one at a time: `git push origin --delete "<branch>"`.
- `--mirror` and `--prune` change or delete every ref at once. Even when the user asks for them by name, explain that and offer named deletions instead; run them only if the user still insists.
- Published tags are referenced by releases and other people's clones. Moving or deleting one needs the same warning and typed second confirmation as a long-lived branch (section 3, step 2).

## 5. Bypassing hooks

Never add `--no-verify` to get past a failing hook (`SKILL.md` section 2, rule 11).
