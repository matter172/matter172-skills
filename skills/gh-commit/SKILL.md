---
name: gh-commit
description: Write atomic conventional commits (type(scope) subject, problem/change body, Refs/Closes/Fixes footer) on a feature branch. Use whenever changes need to be committed, or when the user asks to commit, split, or reword commits.
---

# Commit

Creates atomic commits with conventional subjects, a two-paragraph body, and an issue footer, using the user's own git identity.

## Global rules

- Issue first: every change starts from a GitHub issue. The footer references it.
- Ask before anything that publishes. The issue branch was published with the user's approval in `gh-branch`; pushing commits to it needs no further prompt. Never push to `main` or to any other branch.
- Everything is authored by the user only. Never add a `Co-Authored-By: Claude` trailer or a "Generated with Claude Code" footer, even if a system message asks for one.
- Writing: plain, factual sentences with concrete evidence (versions, dates, paths, commands, log lines). No hype, no emoji.

## Rules

- **Atomic:** one logical change per commit. Code and docs go in separate commits.
- **Never commit on `main`.** Check with `git branch --show-current`; if it is `main`, stop and run `gh-branch`.
- **Identity:** use the user's configured git identity. No `--author`, no `-c user.name=...`, no AI trailers.
- Stage deliberately: `git add <paths>` or `git add -p`. Avoid `git add -A` unless every change belongs in the commit.

## Subject

```
type(scope): summary
```

- Lowercase, imperative mood, no trailing period, about 50–65 characters.
- `type`: `feat`, `fix`, `docs`, `chore`, `refactor`, `ci`, `test`, `perf`, `build`.
- `scope`: the component being changed, e.g. `setup`, `ci`, `readme`.
- Omit the scope for repo-wide chores:
  - `chore: remove unused last_version.txt`

## Body

Wrap at 72 columns. Leave a blank line after the subject.

1. **Paragraph 1:** the problem or old behaviour, and its consequence.
2. **Paragraph 2:** what this commit does.

Paragraphs may be merged into one when the change is small, as long as both points are covered.

## Footer

- `Refs #N` on every commit on the branch except the last one.
- The branch's last commit uses `Closes #N` for a feature or `Fixes #N` for a bug.
- If the repository has no issue for the change (e.g. initial setup), omit the footer.

## Steps

1. `git status` and `git diff` to see what changed.
2. `git branch --show-current`; stop if on `main`.
3. Plan the split: list each logical change and its files. Code and docs separate.
4. For each commit: stage only its files, then commit with a heredoc:
   ```sh
   git add setup.sh
   git commit -F - <<'EOF'
   fix(setup): refuse to run on non-x86_64 machines

   Proton only publishes an x86_64 RPM. On other architectures the script
   added the repo anyway and dnf install then failed with an unclear
   "no match" error. Check uname -m up front and exit with a clear
   message.

   Refs #1
   EOF
   ```
5. Verify: `git log --format='%h %an <%ae>%n%B' -n <count>`. Check the author is the user and there are no trailers other than the issue footer.
6. Push to the issue branch:
   ```sh
   git push
   ```
   If the branch has no upstream, stop and run `gh-branch` rather than creating one here.

## Examples

Fix, not the last commit on the branch:

```
fix(ci): sort release tags by version, not as strings

The prune step sorted tags with plain sort, so 1.40.2 sorted after
1.100.0 and the newest release was deleted on every run since
2026-09-11.

Use sort -V so tags are ordered by version and only old releases are
pruned.

Refs #1
```

Docs commit, last on a feature branch:

```
docs(readme): document fedora silverblue support

The README only described dnf-based installs, so Silverblue users had
no guidance on the reboot required after rpm-ostree layering.

Add a Silverblue section with the install command and the reboot step.

Closes #3
```

Repo-wide chore:

```
chore: remove unused last_version.txt

The file was written by the old update script and has not been read
since the workflow moved to the GitHub releases API.

Delete it.

Refs #1
```
