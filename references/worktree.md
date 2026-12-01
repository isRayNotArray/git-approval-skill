# Worktrees: when, where, setup and cleanup

A worktree is a second folder of the same repository with another branch checked out, so two branches can be worked on at the same time without stashing or switching. Read this before creating or removing one.

## 1. When to use a worktree

Use a plain branch switch by default. A worktree is worth it when:

- the user asks for one → go straight to section 2, no extra question;
- the current folder has uncommitted changes that belong to **other** work than the new branch (changes meant for the new branch simply come along with `git switch -c`, see `references/branch.md` section 4);
- another agent or process needs to work in parallel on a different branch.

In the last two cases, **propose** it; never create one without approval. Say why, where it will be created (section 2) and that dependencies will be installed there, then ask **Create a worktree** / **Switch branch in this folder**.

## 2. Branch name and location

- **Branch name:** pick it exactly like a normal branch — the menu in `references/branch.md` section 3. Creating a worktree is not a reason to skip that question.
- **Location:** `<parent of the repo>/worktrees/<repo>/<branch folder>`, where the branch folder is the branch name with `/` replaced by `-`.

  ```text
  ~/code/shop                                          ← the repo
  ~/code/worktrees/shop/feature-ep17s8-carts-redesign  ← worktree for feature/ep17s8-carts-redesign
  ```

  This keeps worktrees out of the repo, so linters, bundlers and file watchers never scan them, and keeps all of them in one place. If the project rules name another location, use that.
- The folder name is only for the file system. The branch name keeps its `/`. When you need the branch of an existing worktree, read it with `git -C "<dir>" branch --show-current`; never derive it from the folder name.

## 3. Creating a worktree

```bash
git fetch origin
git worktree list                 # is the branch already checked out somewhere?
if git show-ref --verify --quiet "refs/heads/<name>"; then echo "STOP: exists locally"
elif git ls-remote --exit-code origin "refs/heads/<name>" >/dev/null 2>&1; then echo "STOP: exists on remote"
elif [ $? -ne 2 ]; then echo "STOP: could not check the remote"
else
  mkdir -p "<parent>/worktrees/<repo>"
  git worktree add --no-track -b "<name>" "<parent>/worktrees/<repo>/<branch folder>" "origin/<base>"
fi
```

- Base branch per `references/branch.md` section 1: `feature/` and `release/` from `develop`, `hotfix/` from `main`. `--no-track` keeps the new branch from tracking the base branch.
- Keep the quotes: a path with a space in it breaks the command without them.
- If the target folder already exists, stop and tell the user. Do not overwrite or reuse it.
- If the branch already exists and is not checked out anywhere, ask whether to open it in the worktree (`git worktree add "<path>" "<name>"`) instead of creating a new one.
- If the branch is already checked out in another worktree, git refuses. Tell the user where (`git worktree list`). Never use `--force`.

## 4. Setting up the new folder

A new worktree only contains tracked files. Two things are missing:

1. **Dependencies.** Install them in the new folder with the project's package manager, chosen by lockfile: `pnpm-lock.yaml` → `pnpm install`, `package-lock.json` → `npm ci`, `yarn.lock` → `yarn install`, `bun.lockb` / `bun.lock` → `bun install`. For other ecosystems, use the install command from the project's README. No need to ask: installing dependencies is part of creating a worktree, and the proposal in section 1 says so.
2. **Ignored local files** such as `.env`, `.env.local` or local config. List what the original folder has:

   ```bash
   git -C "<original repo>" -c core.quotePath=false ls-files --others --ignored --exclude-standard --directory \
     | grep -vE '(^|/)(node_modules|dist|build|\.next|\.nuxt|\.output|coverage|\.cache|\.DS_Store)/?$'
   ```

   No output means there is nothing to copy. A line ending in `/` is a folder; when the files inside it are listed too, it is only their parent. Show the list to the user and ask **Copy all of them** / **Let me pick** / **Copy nothing**. These files often hold secrets: never copy without asking, and never print their contents.

Then report: worktree path, branch name, base branch, current commit (`git -C "<path>" log -1 --oneline`), what was installed, and which ignored files were copied or left out.

## 5. Cleaning up

Check for worktrees that can go when the user asks, and when you are about to create a new worktree in the same repo.

For each entry in `git worktree list` (except the main folder):

1. Read its branch: `git -C "<dir>" branch --show-current`.
2. Look up its PRs: `gh pr list --head "<branch>" --state all --json number,state`.
3. Look at what the folder still holds: `git -C "<dir>" status --porcelain --ignored`. Lines starting with `!!` are ignored files. Git deletes them together with the worktree **without any warning** — including a `.env` that was copied in and edited since.
4. Decide:
   - at least one `MERGED` PR, no `OPEN` PR, and step 3 lists nothing except dependency and build folders → **propose** removing it;
   - uncommitted changes, or ignored local files such as `.env` → list them, say they will be deleted too, and let the user decide;
   - anything else (open PR, closed without merge, no PR, branch unreadable) → keep it and list it with the reason.
5. Remove only after the user approves: `git worktree remove "<dir>"`, then `git worktree prune`. Add `--force` only for a worktree that still has changes, after the user approved losing them (`SKILL.md` section 2, rule 6).

Removing a worktree does not delete its branch. Delete branches only when the user asks (`SKILL.md` section 3).
