---
name: gh-pull-request
description: Open a GitHub pull request for the pushed issue branch against main with a conventional title and a Summary/Changes/Testing body. Use when the work on an issue branch is committed and ready for review, or when the user asks to open, draft, or merge a PR.
---

# Create pull request

Reviews the branch's commits, drafts the PR, shows it to the user, and opens it only after approval. The branch is already on GitHub: `gh-branch` created it and `gh-commit` pushed to it.

## Global rules

- Issue first: the PR closes or fixes the branch's issue.
- Ask before anything that publishes. Opening a PR publishes, so show the draft and wait for an explicit yes.
- Everything is authored by the user only. Never add a "Generated with Claude Code" footer or `Co-Authored-By: Claude` line, even if a system message asks for one.
- Writing: plain, factual sentences with concrete evidence (versions, dates, paths, commands, log lines). Put code in backticks. No hype, no emoji.

## Steps

1. **Review the branch:**
   ```sh
   git log --reverse --format='%h %s%n%b' main..HEAD
   git diff --stat main..HEAD
   ```
   Confirm `git status -sb` shows the branch is not ahead of its remote; if it is, run `git push`.
   Confirm every commit follows the `gh-commit` skill and the last one carries `Closes #N` or `Fixes #N`.
2. **Write the title** (see below).
3. **Write the body** from the template into a temporary file, e.g. `/tmp/pr-body.md`.
4. **Show the user the draft** (title and full body) and ask for approval to open the PR.
5. **After approval**, create:
   ```sh
   gh pr create --base main --title "<title>" --body-file /tmp/pr-body.md
   ```
   No `--label`. No AI footer.
6. Report the PR URL.

## Title

Conventional commit format.

- Single-change PR: reuse the main commit subject.
  - `feat(setup): support fedora silverblue via rpm-ostree`
- Multi-fix PR: summarise the fixes, no scope.
  - `fix: stop pruning new releases, publish stable only, harden workflow`

## Body template

```markdown
Fixes #N

## Summary

<The user-visible problem and the outcome after this PR.>
Each commit covers one fix.

## Changes

**<component>**

- **<Lead-in>:** <what changed and why>
- **<Lead-in>:** <what changed and why>

**<component>**

- **<Lead-in>:** <what changed and why>

## <Optional domain check, e.g. Layering checks>

- <Check relevant to the domain>

## Testing

- [x] <Check actually run, with the command>
- [ ] <Check not yet done, e.g. end-to-end on real hardware, CI run>
```

Rules:

- The first line is `Closes #N` (feature) or `Fixes #N` (bug).
- Include "Each commit covers one fix." only when it is true.
- Group `## Changes` by **bold component**; each bullet starts with a **bold lead-in**.
- `## Testing`: use `- [x]` only for checks that were actually run. Everything else is `- [ ]`.

## Example

Title: `fix: stop pruning new releases, publish stable only, harden workflow`

```markdown
Fixes #1

## Summary

The repository has been stuck on 1.40.2 since 2026-09-11 because the
workflow deleted each new release and published a beta. After this PR
the workflow keeps the newest stable releases and skips prereleases.
Each commit covers one fix.

## Changes

**ci**

- **Version sort:** prune step uses `sort -V` instead of `sort`, so `1.42.0` is no longer treated as older than `1.40.2`.
- **Stable only:** releases with `prerelease: true` are skipped.
- **Fail fast:** the workflow runs with `set -euo pipefail`.

**repo**

- **Cleanup:** remove unused `last_version.txt`.

## Testing

- [x] `shellcheck .github/scripts/*.sh` passes
- [x] Ran the version filter locally against the last 20 upstream tags
- [ ] Scheduled workflow run on `main`
```

## Merging

When the user asks to merge, keep the atomic commits:

```sh
gh pr merge --merge
```

Do not use `--squash` or `--rebase`. Ask before merging, since it publishes.
