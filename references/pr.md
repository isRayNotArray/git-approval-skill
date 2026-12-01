# Pull requests: title, body, approval, follow-up and merging

Read this before opening, updating or merging a pull request. Project rules (PR templates in `.github/`, `CONTRIBUTING.md`) win over this file: if the repo has a PR template, fill that template instead of section 3.

## 1. Before opening

1. **Base and head.** Head is the current branch. Base follows `SKILL.md` section 3: `feature/` → `develop` (or `main` when the repo has no `develop`), `hotfix/` → `main` then `develop`, `release/` → `main` then `develop`, `develop` → `main`.
2. **One PR per head and base.** Check `gh pr list --head "<branch>" --base "<base>" --state open`. If one exists, tell the user and do not open another: new commits reach it with a normal push, and changing its title or body (`gh pr edit`) goes through section 4 first.
3. **Up to date with the base.** `git fetch origin "<base>"`, then `git log --oneline "HEAD..origin/<base>"`. If that lists commits, say so and offer to catch up first (`references/sync.md` section 2).
4. **Commits are clean.** Validate this branch's own commits: `node <skill-dir>/scripts/validate-commit.mjs "origin/<base>..HEAD"`. Use `origin/<base>`: the local base branch may be missing or stale, and then the check fails or reports other people's commits.
   - Errors in commits made in this conversation and not pushed yet: fix them.
   - Errors in commits that are already pushed, or written by someone else: report them and ask whether to open the PR anyway. Rewriting pushed commits needs approval (`SKILL.md` section 2).
   - Skip this step for a `develop` → `main` release PR.

Nothing is pushed yet. The branch is pushed in section 5, after the user approved the PR.

## 2. Title

Same format as a commit header (`references/commit.md` sections 0–1): `{type}({scope}): {emoji} {subject}`. With squash merges, the PR title becomes the commit on the base branch, so it has to follow the same rules.

- One commit in the PR → use its header.
- Several commits → one header for the whole change, using the type of the main change (`feat` over `fix` over the rest).
- `develop` → `main` release PR → `release: 🏹 <version>`. Take the version from the user, the release notes or `package.json`; if unsure, ask. Never invent one.
- Write the title to a file and validate it like a commit header: `node <skill-dir>/scripts/validate-commit.mjs - < "<title file>"`.
- If the repo squash-merges, GitHub appends ` (#<number>)` to the title. Keep the title a few characters under the limit so the commit header still fits.

## 3. Body

Write section headings and content in the user's language.

```markdown
## Summary
- `path/to/file`: what changed

## Why
- the problem or request behind this change

## Design notes
- why it is done this way, trade-offs, rejected alternatives

## Caveats
- side effects, changed numbers, follow-up work, what reviewers should look at

## Verification
- commands that were run and their results

## Links
issue #2
Task: https://…
```

- **Summary**: one bullet per file or group of files, saying what changed. Not a line-by-line diff narration.
- **Design notes** and **Caveats** are optional: leave the whole section out when there is nothing real to say. Never pad.
- **Verification**: only what actually ran (tests, lint, type check, manual checks) with real results. If something was not verified, say so. Never claim checks that did not run.
- **Links**: the same lines and rules as the commit footer (`references/commit.md` section 2) — keys in English, ask when unsure, `Closes #<n>` only after asking, no links to AI tool conversations. Drop the section if there are no links.
- No AI attribution anywhere in the PR: no "Generated with …", no session or chat links.

## 4. Show it before opening

Show the user, in one message:

````text
feature/ep17s8-carts-redesign → develop   (ready for review)
Pushes 3 commits to origin/feature/ep17s8-carts-redesign

Title: feat(carts): 🎸 redesign the cart page

```markdown
## Summary
...
```
````

Then ask one question with two options: **Open as shown** / **I want changes**. A change typed directly counts as "I want changes": apply it and show the full PR again. A PR is visible to the whole team, so never skip this step unless the user explicitly said not to ask.

## 5. Opening

Only after approval:

```bash
git push -u origin "<branch>"
gh pr create --base "<base>" --head "<branch>" --title "$(cat "<title file>")" --body-file "<body file>"
```

- The user asking for a PR counts as approval to push **this branch** only. Never push other branches along the way.
- The title and the body come from files (`SKILL.md` section 2, rule 12). Do not write them inline or in a heredoc: a body that documents shell code can end the heredoc early and run the rest as commands.
- Ready for review by default. Use `--draft` only when the user asks or the work is knowingly unfinished, and say why.
- Do not set reviewers, assignees, labels or milestones unless the user or the project rules ask for them.
- `hotfix/` and `release/` branches need a second PR into `develop` (unless the repo has no `develop`). After opening the PR into `main`, ask whether to open the `develop` one now or after `main` is merged.
- Do not merge the PR unless the user explicitly asks (section 7).

## 6. After opening

1. Report the PR URL.
2. Check CI once: `gh pr checks <number>`. Report each check as passed, failed or still running. If no check has started yet, say that instead of reporting success.
3. Keep watching only if the user asks (`gh pr checks <number> --watch`).
4. If a check fails, report the failing check and the cause from its log (`gh run view <run-id> --log-failed`). Do not fix it or push on your own; wait for the user.

## 7. Merging (only when the user asks)

1. **Show the state first:** the PR (`gh pr view <number>`) and its checks (`gh pr checks <number>`). If checks failed or are still running, or a review is still pending, say so and ask before going on.
2. **Pick the method.** Follow the project rules. Without one, ask: **Merge commit** (keeps every commit; the default, see `SKILL.md` section 2, rule 9) / **Squash** (one commit on the base, named after the PR title) / **Rebase** (replays the commits without a merge commit).
3. **Merge:** `gh pr merge <number> --merge` (or `--squash` / `--rebase`). Never add `--admin`, which bypasses branch protection. Add `--delete-branch` only when the user asks (`SKILL.md` section 3).
4. **After a `hotfix/` or `release/` PR into `main`:** remind the user of the second PR into `develop` if it is not open yet, and of the version tag (`references/release.md`).

A local merge into `main` or `develop` without a PR follows the same idea: show what will be merged, wait for approval, then `git merge --no-ff --no-edit "<branch>"`. Pushing the result is a separate question (`SKILL.md` section 2, rule 4).
