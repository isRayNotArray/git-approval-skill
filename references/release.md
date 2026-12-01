# Release: version tags

Read this before creating or pushing a tag. In Git Flow, a release is tagged on `main` after the `release/…` (or `hotfix/…`) PR is merged.

## 1. Version

- Use Semantic Versioning: `MAJOR.MINOR.PATCH`. Breaking change → MAJOR (commits mark it with a `BREAKING CHANGE:` footer, `references/commit.md` section 2), new feature → MINOR, fix only → PATCH.
- Follow the prefix the repo already uses (`git tag -l --sort=-v:refname | head`), e.g. `v2.19.0` or `2.19.0`.
- Take the version from the user, the release branch name (`release/v2.19.0`), the release PR title (`release: 🏹 v2.19.0`) or the `package.json` on `main` (`git show origin/main:package.json`, not the copy in your working folder). If they disagree or you are unsure, ask. Never invent a version.
- Make sure the tag does not exist yet. Both commands must print nothing:

  ```bash
  git tag -l "<tag>"
  git ls-remote origin "refs/tags/<tag>"
  ```

## 2. Creating the tag

1. **Tag the merged commit on `main`**, not your local branch:

   ```bash
   git fetch origin main
   git log --oneline -1 origin/main    # the commit to tag
   ```

2. **Show the user** the tag name, the commit it points to and the message, then ask **Create and push** / **Create only** / **Cancel**. Say that a pushed tag is public and often starts a release pipeline.
3. **Create an annotated tag** (it records who tagged and when; lightweight tags do not):

   ```bash
   git tag -a "<tag>" <commit> -m "release: 🏹 <tag>"
   ```

4. **Push only if that was chosen, and only that tag:** `git push origin "<tag>"`. Never `git push --tags`, which publishes every local tag, including stale or experimental ones.
5. Create a GitHub release (`gh release create "<tag>"`) only if the user asks.
6. If the `release/…` or `hotfix/…` branch still has to go back into `develop`, remind the user (`SKILL.md` section 3).

## 3. Published tags are permanent

Other clones, package registries and releases point at published tags. Do not move (`git tag -f`) or delete (`git tag -d`, `git push origin --delete <tag>`) one unless the user insists after the warning in `references/push.md` section 4. If a release is wrong, publish a new version instead.
