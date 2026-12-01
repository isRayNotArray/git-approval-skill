# Branches: types, naming and creation

Read this before creating a branch or a worktree. Two core rules:

1. A branch name always uses a `/` to separate its type, e.g. `feature/ep17s8-carts-redesign`.
2. Always ask the user which naming style to use (section 3). Never decide on your own.

## 1. Branch types (Git Flow)

| Branch | Purpose | Created from | Merged into |
| --- | --- | --- | --- |
| `main` | What is live in production | long-lived | never committed to directly |
| `develop` | Base for ongoing development | `main` | only receives merges |
| `feature/…` | New features (most branches) | `develop` | `develop` |
| `hotfix/…` | Urgent fix for a bug in production | **`main`** (never `develop`, which holds untested work) | `main` **and** `develop` |
| `release/…` | Pre-release testing | `develop` | `main` **and** `develop` |

Infer the type from the task: regular work is `feature/`, fixing something already live is `hotfix/`, preparing a release is `release/`. If you cannot tell, ask for the type first, as its own question (the three types with their purpose from this table). Then show the name menu of section 3 with that type and its base, so the user only ever sees names that can really be created.

If the repo has no `develop` branch, create `feature/` branches from `main` and say so in the question.

## 2. Naming format

```text
<type>/<name>
```

There are three styles for the part after the slash (`feature/` shown; `hotfix/` and `release/` work the same way):

| Style | Example | When to use |
| --- | --- | --- |
| Epic + Sprint + topic | `feature/ep17s8-carts-redesign` | The team tracks Epic / Sprint numbers and one sprint has several branches; the name shows both the sprint and the work |
| Epic + Sprint only | `feature/ep17s8` | The whole sprint happens on this single branch |
| Topic only | `feature/carts-redesign` | No Epic / Sprint numbers: personal projects, ad-hoc requests, chores |

Epic / Sprint styles only make sense for teams that number their Epics and Sprints. Without them, use the topic-only style.

`release/` and `hotfix/` have a fourth style, the Git Flow convention of naming the branch after the version it ships:

| Style | Example | When to use |
| --- | --- | --- |
| Version | `release/v2.19.0`, `hotfix/v2.19.1` | Release branches, and hotfixes that go out as a patch version |

Character rules:

- Lowercase ASCII letters, digits and `-` only. No spaces, non-ASCII characters, underscores or uppercase.
- A version name is the one exception: an optional `v` and two or three numbers separated by dots (`2.19.0`, `v2.19.0`, `1.4`). Use the prefix the repo's tags already use (`git tag -l --sort=-v:refname | head`). Dots are not allowed anywhere else, and `feature/` branches never use a version.
- The Epic / Sprint tag is always `ep<epic>s<sprint>`, e.g. `ep17s8`, placed right after the slash.
- The topic is a few English words describing the work (ideally 2–4), e.g. `carts-redesign`, `login-email-code`.
- Exactly one `/` per branch name.
- Never create a bare `feature`, `hotfix` or `release` branch. Git stores branches as paths, so once `feature` exists nobody can create `feature/…`.

Validation regex. A name is valid when it matches either line. It checks the type, the single slash and the characters; whether the tag, the topic or the version make sense is your job:

```text
^(feature|hotfix|release)/[a-z0-9]+(-[a-z0-9]+)*$
^(hotfix|release)/v?[0-9]+(\.[0-9]+){1,2}$
```

## 3. Ask before creating (required)

Ask one question with the options in this fixed order:

| # | Label (the actual branch name) | Description (when to pick it) |
| --- | --- | --- |
| 1 | `feature/ep17s8-carts-redesign` | Has Epic / Sprint numbers and this sprint will have several branches; shows the sprint and the work at a glance |
| 2 | `feature/ep17s8` | The whole sprint is done on this one branch; no other branches for this sprint |
| 3 | `feature/carts-redesign` | Not tied to any Epic / Sprint: personal projects, ad-hoc requests, chores |
| 4 | Other | The user types a name. With `AskUserQuestion` this option is added automatically — do not add it yourself. The typed name must still follow section 2 |

Rules:

- **Labels are real branch names**, never abstract descriptions like "Epic + topic". The user needs to see the actual name to choose well.
- Write the question and descriptions in the user's language. The question states the task, the branch type and the base branch, e.g. "Which branch name for the cart redesign? (from develop)".
- The descriptions above are written for `feature/`. Reword them for `hotfix/` and `release/` so they talk about the fix or the release.
- **`release/` and `hotfix/` get one more option, placed first: the version name**, e.g. `release/v2.19.0` — "named after the version it ships, the Git Flow convention". The other options keep their order after it.
  - Recommend it for `release/`. For `hotfix/`, recommend it when the user already named the patch version.
  - The version comes from the user or the project (`references/release.md` section 1). **Never invent one.** If it is unknown, show `release/v<X.Y.Z>` and ask for the number once the user picks that option.
- Mark the best fit as recommended without changing the order:
  - Epic / Sprint numbers are known → recommend 1.
  - The work has nothing to do with an Epic / Sprint → recommend 3.
  - The numbers are unknown and no branch in the repo uses the tag (`git branch -a --list '*/ep[0-9]*s[0-9]*'` prints nothing) → recommend 3.
- Epic / Sprint numbers must come from the user in this conversation, or from the ticket or document for this task. **Never guess them from the current branch name or earlier conversations.**
- If the numbers are unknown, show options 1 and 2 as `feature/ep<N>s<M>-carts-redesign` and `feature/ep<N>s<M>`. If the user picks one, ask for the Epic and Sprint numbers before creating the branch.
- Propose the topic yourself from the task; the user can override it with "Other".

Skip the menu only when:

- The user already gave a complete, valid name, e.g. "create `feature/ep17s8-carts-redesign`". If the name is invalid (no slash, uppercase, non-ASCII), point out the problem and ask with the menu.
- The user already answered earlier in this conversation and now says "same style as before".
- The project rules fix the style. Then propose the one name that follows them and ask **Create `<name>`** / **Other name**.

## 4. Creating the branch

After the user picks a name:

```bash
git fetch origin
if git show-ref --verify --quiet "refs/heads/<name>"; then echo "STOP: exists locally"
elif git ls-remote --exit-code origin "refs/heads/<name>" >/dev/null 2>&1; then echo "STOP: exists on remote"
elif [ $? -ne 2 ]; then echo "STOP: could not check the remote"
else git switch --no-track -c "<name>" "origin/<base>"; fi
```

- **Base branch** per section 1: `feature/` and `release/` from `develop`, `hotfix/` from `main`.
- **`--no-track` matters.** Without it the new branch tracks `origin/<base>`, and a later `git pull` or `git push` aims at the base branch. The upstream is set by the first `git push -u origin "<name>"`.
- **The name already exists** (locally or on the remote): do not create anything. Offer **Switch to the existing branch** / **Pick another name** / **Cancel**. Never overwrite with `-f` / `-C`, and never rename it yourself by appending `-2`.
- **Uncommitted changes** (`git status --porcelain` prints something — the usual case when you were about to commit on `main` or `develop`):
  - They belong to the new branch → create it; the changes come along. If git refuses because the base changed the same files, do not force it. Offer **Stash, create, then restore** (`references/undo.md` section 4) / **Branch from the current commit instead** (`git switch -c "<name>"`, then catch up per `references/sync.md` section 2) / **Cancel**.
  - They belong to other work → `references/worktree.md` section 1.
- **Unpushed commits on the local `main` / `develop`** (`git log --oneline "origin/<base>..<base>"`): list them and ask where they belong before branching.
- For a worktree, follow `references/worktree.md` instead of `git switch -c`.
- Report the branch name, its base, and the current commit (`git log -1 --oneline`).
- Creating a branch does not mean pushing it. Push only when the user asks.

When the repository is not set up yet:

- **No commits yet** (`git rev-parse --verify -q HEAD` fails): there is nothing to branch from. The first commit goes on the default branch, still shown to the user first (`references/commit.md` section 4). Branches start with the second change.
- **No `origin` remote:** skip the fetch and the remote check, and create from the local base: `git switch -c "<name>" "<base>"`. Say so in the report.
- **The default branch is not `main`** (`master`, `trunk` …): wherever this skill says `main`, use the repo's default branch (`git symbolic-ref --short refs/remotes/origin/HEAD`).

## 5. Existing branches

These rules apply to **new** branches only. Do not rename existing branches with old-style names (e.g. `ep17s8-carts-redesign`): an open PR may depend on them, and renaming breaks it. Rename only when the user explicitly asks.

## 6. Common mistakes

| Wrong | Problem | Right |
| --- | --- | --- |
| `ep17s8-carts-redesign` | No type, no slash | `feature/ep17s8-carts-redesign` |
| `ep17s7-node-24-hotfix` | Type at the end | `hotfix/ep17s7-node-24` |
| `feature` | No slash; blocks everyone's `feature/…` | `feature/carts-redesign` |
| `feature/Carts_Redesign` | Uppercase and underscore | `feature/carts-redesign` |
| `feature/ep17/s8/carts` | Too many slashes | `feature/ep17s8-carts` |
| `feature/購物車改版` | Non-ASCII characters | `feature/carts-redesign` |
| `release/2-19-0`, `release/2.19.0-final` | Not how a version is written | `release/v2.19.0` |
| `feature/v2.19.0` | Versions are for `release/` and `hotfix/` only | `feature/carts-redesign` |
| (created without asking) | Breaks section 3 | Ask with the menu first |
