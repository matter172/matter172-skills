---
name: gh-branch
description: Create and publish a working branch for a GitHub issue, named <type>/<issue>-<slug>, linked to the issue. Use after an issue exists and before making any commits, or when the user asks to start work on an issue.
---

# Create branch

Creates a branch for an existing issue from `main` on GitHub with `gh issue develop`, so it is published and linked to the issue from the start, and checks it out locally. `gh-commit` pushes to it and `gh-pull-request` opens the PR from it.

## Global rules

- Issue first: every change starts from a GitHub issue. If there is no issue number, run `gh-issue` first.
- Ask before anything that publishes. Creating the branch on GitHub publishes, so show the branch name and wait for an explicit yes.
- Everything is authored by the user only. No AI trailers or footers anywhere.
- Writing: plain, factual sentences. Put code in backticks. No hype, no emoji.

## Naming

```
<type>/<issue>-<slug>
```

- `type`: the conventional commit type of the main change: `feat`, `fix`, `docs`, `chore`, `refactor`, `ci`, `test`.
- `issue`: the GitHub issue number.
- `slug`: 2–4 kebab-case words taken from the issue title.

Examples:

- `feat/3-silverblue-support` for issue #3 "Add Fedora Silverblue (rpm-ostree) support"
- `fix/1-workflow-reliability` for issue #1 "Workflow prunes new releases, publishes betas, and other reliability fixes"

## Steps

1. **Check the working tree:**
   ```sh
   git status
   ```
   Never discard changes. Do not run `git reset --hard`, `git checkout -- .`, `git clean`, or `git stash drop`. If there are uncommitted changes, stop and ask the user how to handle them (commit them, stash them, or carry them onto the new branch).
2. **Update `main`:**
   ```sh
   git switch main
   git pull --ff-only
   ```
   If the fast-forward fails, stop and report it. Do not merge or rebase without asking.
3. **Show the branch name** and ask for approval to create it on GitHub.
4. **After approval, create, link, and check out the branch:**
   ```sh
   gh issue develop 3 --name feat/3-silverblue-support --base main --checkout
   ```
   If a branch with that name already exists locally or on the remote, stop and ask the user. Do not overwrite it.
5. **Confirm it tracks the remote:**
   ```sh
   git status -sb
   ```
   The first line must show `## feat/3-silverblue-support...origin/feat/3-silverblue-support`. If it does not, run `git branch -u origin/feat/3-silverblue-support`.
6. Report the branch name, the base commit (`git log -1 --oneline main`), and that it is linked to the issue.
