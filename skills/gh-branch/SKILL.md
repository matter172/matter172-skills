---
name: gh-branch
description: Create a local working branch for a GitHub issue, named <type>/<issue>-<slug>. Use after an issue exists and before making any commits, or when the user asks to start work on an issue.
---

# Create branch

Creates a local branch for an existing issue from an up-to-date `main`. The branch is not pushed here; `gh-pull-request` pushes it.

## Global rules

- Issue first: every change starts from a GitHub issue. If there is no issue number, run `gh-issue` first.
- Ask before anything that publishes. This skill does not push.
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
3. **Create the branch:**
   ```sh
   git switch -c feat/3-silverblue-support
   ```
4. **Don't push yet.** Pushing happens in `gh-pull-request`, after the user approves.
5. Report the branch name and the base commit (`git log -1 --oneline main`).
